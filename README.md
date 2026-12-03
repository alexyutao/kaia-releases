# Kaia 发布

Kaia 的公开下载与更新分发仓库。这里提供发布说明和安装文件，应用源码保存在独立的私有仓库。下载公开安装包无需 GitHub 登录。

## Windows 当前版本

[Kaia v0.39.0 · 对象同步与衣物资料依据](https://github.com/alexyutao/kaia-releases/releases/tag/v0.39.0)

**[下载 Windows x64 EXE 安装包](https://github.com/alexyutao/kaia-releases/releases/download/v0.39.0/Kaia_0.39.0_x64-setup.exe)** · [MSI 安装包](https://github.com/alexyutao/kaia-releases/releases/download/v0.39.0/Kaia_0.39.0_x64_en-US.msi)

本版改进 WebDAV 对象同步、离线冲突隔离、旧历史大包迁移和图片缓存，并将成分、克重口径、厚薄及成衣尺寸纳入视觉档案资料依据。附件包含更新签名、Windows 更新清单及 `SHA256SUMS-0.39.0.txt`。

## 升级与同步迁移

先从系统托盘退出 Kaia，再覆盖安装。应用标识与用户数据目录保持不变。

首次启用新同步格式时，在“设置 → WebDAV 同步”查看迁移预览，程序会先备份本机数据库。**共享目录迁移后，各设备须使用支持新对象同步格式的构建。** 旧应用可以继续本地使用，更新后再核对离线修改。

## macOS 与 iOS

macOS Apple Silicon 提供 DMG 和签名更新包。DMG 内的应用采用 ad-hoc 签名，未经过 Apple 公证。[下载 Apple Silicon DMG](https://github.com/alexyutao/kaia-releases/releases/download/v0.39.0/Kaia_0.39.0_aarch64.dmg)

iOS ARM64 提供需自行签名的 IPA。安装使用覆盖目标设备的 Apple 开发描述文件，设备须开启开发者模式。[下载 iOS ARM64 IPA](https://github.com/alexyutao/kaia-releases/releases/download/v0.39.0/Kaia_0.39.0_ios-arm64-unsigned.ipa)

## 在线更新与验证

Windows x64 和 macOS Apple Silicon 可在“设置 → 通用 → 应用更新”检查、下载并验证签名更新。尚使用私有更新源的旧安装可先手动安装公开安装包，随后使用公开更新源。

更新签名用于验证更新包的来源和完整性。Windows 安装包可能显示系统的发布者提示。

历史安装包和完整说明见 [Releases](https://github.com/alexyutao/kaia-releases/releases)。本仓库使用独立提交历史，不分发私有应用源码。
