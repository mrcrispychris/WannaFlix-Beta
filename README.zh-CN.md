<p align="center">
  <img src="logo.png" alt="WannaFlix VPN" width="180">
</p>

<h1 align="center">WannaFlix Beta</h1>

<p align="center">
  <strong>WannaFlix VPN</strong> 公开测试版<br>
  在正式发布前供用户抢先体验。
</p>

<p align="center">
  <img alt="Beta" src="https://img.shields.io/badge/Status-Public%20Beta-c41e3a?style=for-the-badge">
</p>

<p align="center">
  <a href="README.md">English</a> · 简体中文
</p>

---

## 什么是 WannaFlix VPN？

**WannaFlix VPN** 是一款多平台 VPN 客户端。使用您的 WannaFlix 访问令牌（access token）登录，下载服务器列表，即可在 Android、Windows、macOS 和 Linux 上通过应用连接。

本仓库**不包含**应用源代码，仅用于发布**公开测试版安装包**，并收集愿意提前试用新版本的用户的反馈。

### 与 FlClash 的关系

WannaFlix VPN 是 [FlClash](https://github.com/chen08209/FlClash) 的修改版本。FlClash 是一款基于 Clash.Meta（mihomo）的开源多平台代理客户端，采用 **GPL-3.0** 许可证。

我们保留了 FlClash 的原始版权声明。FlClash 的作者**不**发布 WannaFlix 的安装包，也不对本产品负责。

---

> **使用 OpenWrt 路由器？** 请改用 [WannaFlix for OpenWrt](https://github.com/mrcrispychris/WannaFlix-OpenWrt)，它可以覆盖您网络中的所有设备。

## 获取测试版

1. 打开本 GitHub 仓库的 **Releases** 页面。
2. 从最新（或指定）的测试版本中下载适合您平台的安装包。
3. 安装测试版，或用它替换您当前的 WannaFlix 版本。
4. 使用您平时的 WannaFlix 访问令牌登录。

请选择与您的设备相符的文件。`*` 代表版本号，例如 `1.2.0`：

| 平台 | 设备 | 下载文件 |
| --- | --- | --- |
| **Android** | 大多数手机和平板（ARM64） | `WannaFlix-*-android-arm64-v8a.apk` |
| | 较旧的 32 位设备 | `WannaFlix-*-android-armeabi-v7a.apk` |
| | Intel/AMD 设备和模拟器 | `WannaFlix-*-android-x86_64.apk` |
| **Windows** | 大多数电脑（Intel/AMD，x64） | `WannaFlix-*-windows-amd64-setup.exe` |
| | ARM 电脑，例如骁龙笔记本 | `WannaFlix-*-windows-arm64-setup.exe` |
| | 便携版，无需安装（x64 或 ARM64） | `WannaFlix-*-windows-amd64.zip` 或 `WannaFlix-*-windows-arm64.zip` |
| **macOS** | Apple 芯片（M1 及更新机型） | `WannaFlix-*-macos-arm64.dmg` |
| | Intel 芯片的 Mac | `WannaFlix-*-macos-amd64.dmg` |
| **Linux** | Debian 和 Ubuntu（Intel/AMD，x64） | `WannaFlix-*-linux-amd64.deb` |
| | Debian 和 Ubuntu（ARM64） | `WannaFlix-*-linux-arm64.deb` |
| | 其他发行版（仅 ARM64） | `WannaFlix-*-linux-arm64.AppImage` |
| **OpenWrt 路由器** | | 请见 [WannaFlix for OpenWrt](https://github.com/mrcrispychris/WannaFlix-OpenWrt) |

Android 手机如不确定，请选择 **arm64-v8a**。Windows 电脑请选择 **amd64-setup.exe**，除非您确定电脑使用的是 ARM 处理器。

### 在 Linux 上安装

在下载文件所在的文件夹中打开终端。

Debian 和 Ubuntu：

```sh
sudo apt install ./WannaFlix-*.deb
```

AppImage：

```sh
chmod +x WannaFlix-*.AppImage
./WannaFlix-*.AppImage
```

### 安全提示

- **Android：** 如有提示，请允许从浏览器或文件管理器安装应用。由于应用并非来自 Play 商店，Google Play 保护机制可能会发出警告。
- **Windows：** 首次运行时，SmartScreen 可能会显示警告。请选择**更多信息 > 仍要运行**。
- **macOS：** 安装包已由 Apple 签名并公证。

如需校验下载的文件，请与发布页面上的 `SHA256SUMS` 进行比对。该文件和 Linux 安装包还附有 `.asc` 签名。

---

## 测试指南

感谢您帮助我们改进 WannaFlix。有用的反馈应当具体、可复现，并注明对应的版本。

### 开始之前

- 记下您安装的**确切版本标签**或文件名（例如 `WannaFlix-1.2.0-…`）。
- 记下您的**系统版本**（Android / Windows / macOS / Linux 发行版）和设备类型。
- 如有可能，请在可以重置的设备上测试，或在 VPN 出现故障也不会影响重要工作的环境中测试。

### 建议测试的内容

- 首次启动，以及使用访问令牌登录
- 连接、断开和重新连接
- 切换服务器或模式（如该版本提供）
- 休眠、重启或网络变化（Wi‑Fi ↔ 移动数据）后应用的表现
- 从之前的测试版或正式版升级（如适用）

### 需要报告的内容

请在本仓库的 **Issues** 页面（或您的 WannaFlix 联系人指定的渠道）报告问题，并提供：

1. **版本** — 版本标签，或安装包 / APK 的确切文件名
2. **设备** — 操作系统、版本和架构（例如 Windows 11 ARM64、Android 14 arm64、Ubuntu 24.04 x64）
3. **步骤** — 按顺序说明您的操作
4. **预期与实际结果** — 本应发生什么，实际发生了什么
5. **截图或简短录屏**（涉及界面问题时）
6. **相关日志**（如果您能获取，见下文）
7. **您已尝试过的解决办法**（重新安装、更换令牌、重启等）

### 好的问题标题示例

- `Windows ARM64：休眠后启用 TUN 时应用崩溃`
- `Android：令牌登录成功，但服务器列表一直为空`
- `macOS：DMG 可以打开，但首次启动时应用被阻止`
- `Linux（Ubuntu 24.04）：断开连接后无法上网`

请避免使用“用不了”或“有 bug”这类含糊的标题。

### 升级后出现的问题

如果某项功能在较早的测试版中正常，更新后却出现问题：

- 请写明**两个**版本（旧版本 → 新版本）
- 说明全新安装与升级安装的结果是否不同
- 提及您在两个版本之间更改过的设置

我们也欢迎正面反馈：“在 Wi‑Fi 下连接比 1.1.09 更快”和崩溃报告一样有帮助。

### 日志与隐私

- 请尽量提供问题发生当次的日志。
- **请勿**在公开的 issue 中粘贴您的 WannaFlix 访问令牌、密码或其他账户机密信息。
- 请尽可能遮盖截图中的个人信息。

---

## 关于测试版软件

- 功能和界面可能在不同测试版之间发生变化，且不一定提供长期的过渡方案。
- 测试版可能不如您日常使用的版本稳定。
- 如发现严重问题，我们可能会撤回或替换某个版本。
- 反馈可能会合并处理；我们不一定逐一回复，但都会查看。

如果某个测试版导致您无法连接，请从 **Releases** 安装上一个版本，或使用您已知可正常工作的安装包，直到修复版本发布。

---

## 支持与社区

- **测试版下载：** 本仓库的 **Releases** 页面
- **问题报告 / 反馈：** 本仓库的 **Issues** 页面
- **WannaFlix Telegram：** [加入频道](https://telegram.me/+8_vEJYAkTXlhYzA1)

如有与测试版无关的账户或订阅问题，请通过您平时的渠道联系 WannaFlix 客服，而不要提交 GitHub issue。

---

## 许可证与署名

此处发布的 WannaFlix VPN 安装包基于 FlClash 及相关开源组件。

- FlClash：[github.com/chen08209/FlClash](https://github.com/chen08209/FlClash)（GPL-3.0）
- Clash.Meta / mihomo 及其他第三方组件遵循各自的许可证

本仓库仅用于**发布测试版和收集反馈**。修改后应用的源代码将根据适用的开源许可证，在需要时另行提供。
