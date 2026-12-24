<p align="center">
  <img src="assets/helix-beacon-feature-overview.png" alt="Helix Beacon — find your devices and connect from anywhere" width="100%">
</p>

<p align="center">
  <a href="https://github.com/advai-x/helix-beacon/releases/tag/v0.2.0"><img alt="GitHub release v0.2.0" src="https://img.shields.io/badge/release-v0.2.0-0A7F83"></a>
  <img alt="Platform: macOS" src="https://img.shields.io/badge/platform-macOS-111111?logo=apple">
  <img alt="Architecture: Universal" src="https://img.shields.io/badge/architecture-Universal-0A7F83">
</p>

<p align="center">
  <strong><a href="https://github.com/advai-x/helix-beacon/releases/tag/v0.2.0">Download for Mac</a></strong>
  · <a href="#中文介绍">中文介绍</a>
</p>

Helix Beacon helps you discover nearby devices and connect to your own devices away from home or the office. On Mac, you can inspect network details, make an SSH connection, and share local discovery data with your CLI or MCP tools.

## What you can do

- **Discover devices on your local network.** See other devices running Beacon via Bonjour. Give them aliases and look up their hostnames and IP addresses.
- **See your devices across networks.** Sign in with the same Passport account and connect Beacon’s built-in WireGuard tunnel. Discoverable devices on the account appear in your device list with their remote status.
- **Open an SSH session.** From a device’s details on Mac, copy an SSH command or open Terminal. Use a reachable LAN address or the Beacon tunnel. Tunnel access requires a TCP port grant from the device hosting the service.
- **Work with local tools.** Use the Mac CLI or enable the local MCP server under **Settings → MCP** to access device, network, and activity information.

## Beacon in action

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/helix-beacon-local-discovery.png" alt="Helix Beacon shows nearby devices, hostnames, and a discoverability switch" width="100%">
      <br><strong>Discover nearby devices</strong><br>
      View device details and give devices aliases to recognize them at a glance.
    </td>
    <td width="50%" valign="top">
      <img src="assets/helix-beacon-remote-ssh.png" alt="Helix Beacon offers Open Terminal and Copy SSH command for a device over the Beacon tunnel" width="100%">
      <br><strong>Connect over SSH</strong><br>
      Open Terminal or copy an SSH command for a device you are authorized to access.
    </td>
  </tr>
</table>

## Download

The [macOS v0.2.0 release](https://github.com/advai-x/helix-beacon/releases/tag/v0.2.0) provides a Universal build for **Apple silicon** and **Intel** Macs running **macOS 13 or later**. iPhone and iPad builds are in internal testing.

## Install from GitHub

1. In the release’s **Assets** section, download the `.dmg`.
2. Open it, drag **Helix Beacon** to **Applications**, then launch it from there.
3. For remote access, sign in under **Settings → Account** and connect under **Remote Gateway**. If macOS asks you to approve the system extension, use **Open System Settings** from the gateway page and follow the prompt. Approve the VPN configuration when prompted.

The DMG is signed with Developer ID and notarized by Apple. To verify it, save the DMG and its `.sha256` file in the same folder and run:

```sh
shasum -a 256 -c Helix-Beacon-0.2.0-Build-93-macOS.dmg.sha256
```

## Discoverability and access

Discoverability is off by default. Turn it on in your device’s details to appear on the local network and to other Beacon devices on the same account. For access over the tunnel, the device hosting the service manages which devices can reach each TCP port. SSH still uses the target device’s own login credentials.

Read about local discovery and data handling in the [Privacy Policy](https://advai-x.github.io/helix-beacon/privacy/).

## Releases and support

- [All releases](https://github.com/advai-x/helix-beacon/releases)
- [Support](https://advai-x.github.io/helix-beacon/)
- [Reporting a problem](SUPPORT.md)

This repository hosts product documentation and packaged releases. The application source is maintained separately.

---

## 中文介绍

Helix Beacon 可以发现局域网里运行 Beacon 的设备，也可以通过内置 WireGuard 隧道访问其他网络中的设备。Mac 版支持查看主机名和 IP、打开 SSH 终端或复制 SSH 命令，并提供本地 CLI 和 MCP 服务。

- **发现设备**。本机默认不对其他设备可见。在「此 Mac」或「此设备」详情中打开允许发现开关，即可在局域网和同账号 Beacon 网络中显示。
- **连接隧道**。在「设置 → 账号」登录 Passport，然后在「远程网关」连接隧道。使用同一账号的可发现设备会出现在列表中。通过隧道访问 SSH 时，需要在运行 SSH 服务的设备上授权 TCP 22。
- **安装 Mac 版**。在 [v0.2.0 Release](https://github.com/advai-x/helix-beacon/releases/tag/v0.2.0) 的 **Assets** 中下载 DMG，打开后拖入「应用程序」。支持 Apple 芯片和 Intel Mac，要求 macOS 13 或更高版本。iPhone 和 iPad 版本仍在内测。
- **首次连接**。如果 macOS 要求批准系统扩展，可以从「远程网关」点击「打开系统设置」，按提示批准扩展并允许添加 VPN 配置。

遇到问题可查看[支持页面](https://advai-x.github.io/helix-beacon/)。了解本地发现和数据处理方式，请阅读[隐私政策](https://advai-x.github.io/helix-beacon/privacy/)。
