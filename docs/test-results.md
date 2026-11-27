# 验证记录 / Test Results

> 最后更新：2026-11-27  
> 项目状态：暂停维护。  
> 环境：OnePlus PJA110 / Android 16 (API 36) / arm64-v8a / KernelSU 3.3.1 / SELinux Enforcing。  
> 这是真实验证摘要，不是安全认证，也不代表所有机型可用。

## 最终构建

| 项目 | 值 |
| --- | --- |
| 版本 | 0.1.3 |
| 模块包 | `releases/android-smb-relay-0.1.3.zip` |
| 大小 | 37,642,924 字节 |
| SHA-256 | `0a3438a244fc7a84245e1e56db71da91bca3a525c440c54908668eb705accef2` |
| Samba | Termux Samba 4.25.1 aarch64 |
| Termux 依赖锁 | `build/termux-aarch64.lock`，41 个包 |
| asrd | Go，`CGO_ENABLED=0 GOOS=linux GOARCH=arm64` |

## 已验证 / Verified

- 模块安装；重启后自动启动 `asrd` / `smbd` / WebUI。
- stale PID 修复后，重启不会把 PID 复用误判为 asrd；已实测自动启动。
- SMB2/SMB3 连接，SMB1 拒绝。
- 匿名读写 `Internal` → `/storage/emulated/0`。
- Windows 11 24H2 兼容账号 `android` / `admin` 可认证连接。
- WebUI 中文界面；默认关闭登录认证，局域网直接访问。
- WebUI Shares 页面显示 SMB 地址、读写/只读、匿名/密码、可见/隐藏。
- WebUI Connect 页面与 `/downloads/` 客户端脚本下载。
- 0.1.3 打包 `samba-dcerpcd` + `rpcd_*`，修复 Samba ≥4.15 的 IPC$ 命名管道缺失。
- 0.1.3 修复 `smbd -l` 日志路径问题，WebUI 可读取 `smbd.log`，兼容旧 `log.smbd`。
- 0.1.3 新增 KernelSU 模块页 WebUI 入口、可信 Wi-Fi 白名单/只读降级。
- Windows 一键脚本 `.cmd` 使用 CRLF，`-Share Internal` 正确传递，不再出现空共享名。
- 服务端签名 `default`（不强制签名），Windows 24H2 客户端可按需签名。
- 早期版本的大文件/多文件验证：1 GiB、4 GiB+1 哈希一致；1000 文件；双客户端。
- watchdog 重启、Wi-Fi 断开恢复、API/CSRF/认证（认证关闭前）等已测试。

## 未验证 / Untested

- Android 15、Android 17、Magisk、其他 arm64 机型。
- Linux/macOS 真机客户端（脚本仅语法检查，WSL `smbclient` 已测）。
- 热点/VPN 实际转发。
- 完整卸载后重装的全流程。
- 16 KB page size 真机验证（二进制 LOAD 对齐 0x4000，标为 Likely）。
- Windows 11 24H2 Pro/Enterprise 的**纯匿名** guest 连接（系统已移除 guest 回退，必须使用账号）。
- Windows 一键脚本的最终映射需要在客户端 `Workstation` 服务正常时复测。

## Windows 连接说明

Windows 11 24H2 Pro/Enterprise 默认强制 SMB 签名，匿名 guest 会被系统策略阻止，常见错误：

- `System error 1272`
- `0xC05D0003`（STATUS_SMB_NO_SIGNING_ALGORITHM_OVERLAP）
- Android 端 `0xC000020C`（STATUS_CONNECTION_DISCONNECTED）

处理方式：使用 `tools/windows-oneclick.cmd`；它会先尝试匿名，失败后自动使用 `android` / `admin`，并通过手机 WebUI API 创建账号。用户只需输入手机 IP。

**注意：Windows 11 24H2 Pro/Enterprise 无法保证纯匿名 SMB；这是微软客户端策略限制。**

## 关键数据

- 发布包大小与 SHA-256 见上表；`releases/SHA256SUMS` 提供校验文件。
- Termux 包锁：`build/termux-aarch64.lock`（41 行）。
- Samba 二进制前缀：`/data/adb/android-smb-relay`。
- 模块数据：`/data/adb/android-smb-relay`；用户文件：`/storage/emulated/0`。

## 安全声明

本仓库按使用者要求提供**可信局域网**配置：匿名整盘读写、WebUI 默认无认证、Windows 兼容账号为弱密码 `admin`。  
**不要用于不可信网络或公网。** 详见 [security.md](security.md)。
