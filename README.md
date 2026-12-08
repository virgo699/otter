# Otter Proxy

Otter Proxy 的公开下载仓库，提供安装脚本、各平台预编译程序和 `SHA256SUMS`。安装时无需 GitHub 账号或访问令牌。

## Linux 服务端：一键安装和管理

```bash
curl -fsSL https://raw.githubusercontent.com/virgo699/otter/main/scripts/bootstrap.sh | sudo bash
```

运行后显示交互菜单，可安装、查看节点链接、修改端口、启动/停止、更新版本或卸载服务端。

非交互部署（默认端口 443，自动识别公网 IP）：

```bash
curl -fsSL https://raw.githubusercontent.com/virgo699/otter/main/scripts/bootstrap.sh \
  | sudo bash -s -- server --port 443
```

部署会生成证书、配置和 `otter://...` 节点链接；以 root 在 Linux 上运行时会配置 systemd 和内核网络参数，可用 `--no-systemd`、`--no-tune` 关闭对应操作。请放行所选端口的 TCP 和 UDP 流量，并妥善保管节点链接。

## macOS / Linux 客户端

将 `otter://...` 替换为服务端生成的节点链接：

```bash
curl -fsSL https://raw.githubusercontent.com/virgo699/otter/main/scripts/bootstrap.sh \
  | bash -s -- client --link 'otter://...' --daemon
```

本地 SOCKS5 和 HTTP 代理监听 `127.0.0.1:1080`。macOS 默认设置系统代理；可加 `--no-system-proxy` 跳过。停止后台客户端并恢复系统代理：

```bash
curl -fsSL https://raw.githubusercontent.com/virgo699/otter/main/scripts/bootstrap.sh \
  | bash -s -- client --stop
```

## Windows 客户端

在 PowerShell 中运行：

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/virgo699/otter/main/scripts/connect-client.ps1))) -Link 'otter://...' -Background
```

加 `-AutoStart` 可在登录 Windows 后自动启动。默认启用当前用户的系统代理；可加 `-NoSystemProxy` 跳过。

```powershell
# 查看状态
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/virgo699/otter/main/scripts/connect-client.ps1))) -Status

# 停止并恢复系统代理
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/virgo699/otter/main/scripts/connect-client.ps1))) -Stop
```

## 下载与校验

在 [Releases](https://github.com/virgo699/otter/releases) 下载对应平台的程序包和 `SHA256SUMS`。安装脚本使用的文件名为：

| 平台 | 文件 |
| --- | --- |
| Linux x86_64 | `otter-proxy-linux-x86_64.tar.gz` |
| Linux arm64 | `otter-proxy-linux-aarch64.tar.gz` |
| macOS Apple Silicon | `otter-proxy-darwin-aarch64.tar.gz` |
| macOS Intel | `otter-proxy-darwin-x86_64.tar.gz` |
| Windows x86_64 | `otter-proxy-windows-x86_64.zip` |
| Android JNI arm64 / x86_64 | `otter-proxy-android-jni.tar.gz` |

下载程序包和同一版本的校验文件后，在下载目录检查对应文件：

```bash
# Linux 示例
grep '  otter-proxy-linux-x86_64.tar.gz$' SHA256SUMS | sha256sum -c -

# macOS 示例
grep '  otter-proxy-darwin-aarch64.tar.gz$' SHA256SUMS | shasum -a 256 -c -
```

Windows 可运行 `Get-FileHash .\otter-proxy-windows-x86_64.zip -Algorithm SHA256` 并与 `SHA256SUMS` 中对应项核对。

安装脚本默认下载最新稳定版本；Bash 使用 `--version <tag>`、PowerShell 使用 `-Version <tag>` 可指定版本。运行脚本时传入 `--help` / `-Help` 查看全部参数。本仓库提供预编译程序，不包含 Rust 源码或源码编译回退。
