# 项目复盘与研发思路

> 状态：**暂停维护（2026-11-27）**  
> 目的：记录这个项目为什么这样设计、踩过哪些坑、当前完成度，以及后续恢复时从哪里继续。  
> 仓库：https://github.com/K3huazhi/android-smb-relay

## 1. 目标

把一台已经 Root 的 Android 手机（Android 15–17 / arm64 / KernelSU 或 Magisk）变成局域网 SMB 文件服务器：

- 不依赖 Android App，不依赖 Termux 常驻环境；
- Samba `smbd` 随模块打包，随系统启动；
- 有独立 WebUI 管理共享、用户、网络、日志；
- 有 `smbctl` CLI 和 watchdog；
- 电脑端能快速挂载；
- 构建可复现，发布包可校验；
- 对兼容性只写真实测试结果，不虚构。

## 2. 最终架构

```text
Android init / KernelSU / Magisk
        │
        ├── service.sh
        │      └── scripts/start.sh
        │             ├── bin/asrd (Go supervisor)
        │             │      ├── 静态 WebUI :8080
        │             │      ├── 配置/共享/用户 API
        │             │      ├── Samba 配置生成与生命周期
        │             │      ├── 网络接口选择
        │             │      └── watchdog
        │             └── bin/smbd -D
        │                    ├── lib/ Samba 依赖
        │                    └── libexec/samba/samba-dcerpcd + rpcd_*
        │
        └── /storage/emulated/0  （Internal 共享根）
```

### 关键目录

- 模块：`/data/adb/modules/android-smb-relay`
- 持久数据：`/data/adb/android-smb-relay`
- Samba 配置：`/data/adb/android-smb-relay/samba/smb.conf`
- 日志：`/data/adb/android-smb-relay/logs/`
- WebUI：`/data/adb/modules/android-smb-relay/webui`
- KernelSU 模块入口：`webroot/index.html`

## 3. 关键设计决策

### 3.1 为什么用 Termux Samba 二进制，而不是自己编译

- 手机端没有完整构建环境，交叉编译 Samba 的依赖链非常长。
- Termux 的 aarch64 Samba 4.25.1 已经过实际使用验证。
- 通过 41 个 `.deb` 的 SHA256 锁定依赖，构建时解包、前缀 patch、重新打包，避免运行时依赖 Termux。
- 把编译期前缀 `/data/data/com.termux/files/usr` 替换为 `/data/adb/android-smb-relay`，`smbd` 才能找到 `lib/` 和 `libexec/`。

### 3.2 为什么 `smbd` 必须 daemon 模式

早期用 `smbd -F` 前台运行，在 Android 上出现：

```text
get_remote_hostname failed - Invalid argument
```

随后进程退出。改为 `smbd -D`，由 PID 文件 + 短轮询监管，稳定运行。

### 3.3 为什么关闭 sendfile / mmap / aio

大文件传输在约 192 MiB 处出现连接重置。最终确认是 Android FUSE 与 Samba 的零拷贝路径不兼容：

```ini
use sendfile = no
use mmap = no
aio read size = 0
aio write size = 0
smb2 max read = 1048576
smb2 max write = 1048576
```

之后 1 GiB、4 GiB+1 校验通过。

### 3.4 为什么 `asrd` 用 Go 写

- 单文件静态二进制，`CGO_ENABLED=0`，无 Android 运行时依赖；
- 适合做 supervisor、HTTP API、Unix socket CLI、日志轮转；
- 交叉编译简单；
- 标准库足够，不需要第三方框架。

### 3.5 为什么 WebUI 完全静态

- 不引 CDN、不引 Node/Python 运行时；
- 原生 HTML/CSS/ES modules；
- CSP、HttpOnly Cookie、CSRF、LAN-only 过滤；
- 模块升级后浏览器不能拿到旧资源，因此静态文件禁用缓存。

### 3.6 存储路径：FUSE 与 `/data/media/0`

`/storage/emulated/0` 在用户解锁前可能是空挂载点，不能只看目录是否存在。实现上：

- 检测 FUSE magic `0x65735546`；
- 未就绪时回退 `/data/media/0`；
- 用户解锁后重新映射。

### 3.7 网络选择

- 只选有 IPv4 的 Wi-Fi / Ethernet / USB；
- 排除蜂窝；
- 排除 VPN（`tun*`、`wg*`、`vgate*`、`v4-*`、`clat` 等）；
- Wi-Fi 断开进入 `waiting_network`，恢复后重启 SMB。

### 3.8 构建可复现

- `build/fetch-termux.py` 按锁文件下载 41 个包；
- `build/bundle.py` 解包、合并、去重；
- `build/patch-prefix.py` 替换前缀；
- `build/zip.py` 固定时间戳、排序条目；
- 发布包提供 `SHA256SUMS`。

## 4. 踩过的关键坑

### 4.1 `lib/lib/` 嵌套

打包时把发布包的 `lib/` 再放进 `lib/`，导致 `smbd` 找不到库。构建脚本改为先删 staging 的 `lib/` 再复制内容；发布校验要求 `lib/lib/` 条目为 0。

### 4.2 `smbd -l <dir>` 导致日志丢失

`-l` 被 Samba 当成日志 basename，覆盖 `smb.conf` 的绝对 `log file`，实际写到 `logs/log.smbd`，WebUI 读不到。最终不再传 `-l`，并兼容读取旧文件。

### 4.3 `samba-dcerpcd` 缺失导致 `0xC000020C`

Samba ≥ 4.15 的 IPC$ 命名管道由 `libexec/samba/samba-dcerpcd` 提供。旧发布包只打了 `bin/` 和 `lib/`，`smbd` 拉起 dcerpcd 失败，ready 管道得到 `EPIPE`，客户端看到：

```text
SMB2_CREATE ... 0xC000020C
NT_STATUS_CONNECTION_DISCONNECTED
```

MT Manager 这类“先枚举共享再挂载”的客户端完全连不上。0.1.3 已打包 `samba-dcerpcd` + 8 个 `rpcd_*`，构建时缺失直接失败。

### 4.4 重启后 asrd 不启动

`run/asrd.pid` 在重启后保留，旧 PID 可能被其他进程复用；`start.sh` 只用 `kill -0` 判断，误以为 asrd 已在运行。修复为：

- 读取 `/proc/<pid>/cmdline`；
- 只有包含 `asrd` 才认为在运行；
- 否则删除 stale pid 并启动。

### 4.5 Windows `.cmd` 的 LF 换行

批处理文件使用 LF 时，`cmd.exe` 参数解析错位，`-Share Internal` 丢失，最终访问 `\\IP\`，报“找不到网络名”。所有 `.cmd` 必须 CRLF；仓库用 `.gitattributes` 固定。

### 4.6 Windows 11 24H2 匿名策略

这是项目暂停时仍未彻底解决的外部限制：

- Windows 11 24H2 Pro/Enterprise 默认强制 SMB 签名；
- 匿名 guest 会话无法协商签名；
- 微软在该版本移除了 guest 回退；
- 常见错误：`1272`、`0xC05D0003`、Android 端 `0xC000020C`。

已实现的 Windows 一键脚本：

- 自动 UAC；
- 设置 `AllowInsecureGuestAuth=1`（SYSTEM + Policies）；
- 匿名模式关闭客户端签名要求；
- 先真正尝试匿名；
- 失败后自动使用 `android/admin` 账号，并通过手机 WebUI API 创建账号；
- 用户只需输入手机 IP。

**结论：Windows 11 24H2 Pro/Enterprise 上无法保证纯匿名 SMB 连接。** 这是微软客户端策略，不是 Samba 配置能单独解决的。真正匿名需要 Windows Home/旧版，或使用不受支持的 SMB1 方案；项目选择自动账号兜底。

### 4.7 其他

- WebUI 保存端口后重复绑定：同配置不再重启；
- WebUI 缓存旧 JS：静态资源改 `no-cache`；
- 配置更新死锁：`UpdateConfig` 持锁调用 `RestartSMB` 导致互相等待，改为释放锁再应用；
- `smbpasswd` 密码不能进 argv，使用 stdin；
- 卸载不删除 `/storage/emulated/0` 用户文件。

## 5. 当前完成度

### 已验证

- Android 16 / OnePlus PJA110 / KernelSU 3.3.1 / arm64；
- SMB2/SMB3，SMB1 拒绝；
- 匿名共享 `/storage/emulated/0`；
- 1 GiB、4 GiB+1 哈希一致；
- 1000 文件、双客户端；
- watchdog、Wi-Fi 恢复；
- WebUI、API、CSRF、日志；
- 重启自动启动（stale PID 修复后）；
- 0.1.3 的 `samba-dcerpcd` 修复；
- Windows 一键脚本的参数/策略逻辑（最终映射受 Windows 客户端状态影响）。

### 未验证

- Android 15、Android 17、Magisk、其他机型；
- Linux/macOS 真机客户端；
- 热点/VPN 实际转发；
- 完整卸载/重装；
- 16 KB page size 真机；
- Windows 11 24H2 纯匿名连接（系统限制）。

详见 [test-results.md](test-results.md)、[android-compatibility.md](android-compatibility.md)。

## 6. 安全模型

这是按项目所有者要求做的**可信局域网**方案：

- 匿名可写整盘共享；
- WebUI 可关闭认证；
- Windows 兼容账号使用弱密码 `admin`；
- 不关闭 SELinux，不修改系统策略。

**不要部署到不可信网络或公网。**

## 7. 如果以后恢复项目

优先级建议：

1. 在真实 Windows 11 24H2 Pro 上完整跑通一键脚本，确认账号兜底路径；
2. 确认 KernelSU 安装 0.1.3 后 `samba-dcerpcd` 的 libexec 符号链接正确；
3. 补 Linux/macOS 真机客户端测试；
4. 验证 Magisk 路径；
5. 补 16 KB page size、完整卸载/重装；
6. 若必须纯匿名 Windows，评估 SMB1 或 Windows Home，不建议作为默认。

## 8. 关键文件索引

- [README](../README.md)
- [architecture.md](architecture.md)：进程、状态机、watchdog、配置
- [build.md](build.md)：41 包锁定、前缀 patch、确定性 zip
- [security.md](security.md)：威胁模型与匿名风险
- [android-compatibility.md](android-compatibility.md)：兼容性矩阵
- [troubleshooting.md](troubleshooting.md)：排障
- [test-results.md](test-results.md)：最终验证数据
- [research/](research/)：Android / KernelSU / Magisk / Samba / SELinux / 存储 / 网络调研
- [third-party.md](third-party.md)：Samba / Termux 许可证与来源
