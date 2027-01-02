# Kaia v0.43.5

[查看发布说明](https://github.com/alexyutao/kaia-releases/releases/tag/v0.43.5) · [所有历史版本](https://github.com/alexyutao/kaia-releases/releases)

Kaia 的公开安装包可直接下载，无需登录 GitHub。本次更新适用于 Windows x64、macOS Apple Silicon 和 iOS ARM64。

| 平台 | 安装包 | 文件校验 |
| --- | --- | --- |
| Windows x64 | [下载 EXE（推荐）](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/Kaia_0.43.5_x64-setup.exe) · [下载 MSI](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/Kaia_0.43.5_x64_en-US.msi) | [SHA-256](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/SHA256SUMS-0.43.5.txt) |
| macOS Apple Silicon | [下载 DMG](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/Kaia_0.43.5_aarch64.dmg) | [SHA-256](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/SHA256SUMS-0.43.5-macos-arm64.txt) |
| iOS ARM64 | [下载未签名 IPA](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/Kaia_0.43.5_ios-arm64-unsigned.ipa) | [SHA-256](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.5/SHA256SUMS-0.43.5-ios-arm64.txt) |

## 本版变化

- 对话和训练页共用同一份训练记录。可以在对话中补记临时动作、替换动作或核对过去的训练。
- 首次保存实绩时需填写实际训练日期。训练结束前会提醒你核对尚未记录的动作，也可以明确标记为部分完成。
- 同一计划可以共用长期规则和计划说明，下一轮目标会随训练记录保留。

## 安装与升级

**建议先备份本机数据。** 如果在多台设备间同步训练记录，请将这些设备都升级到 v0.43.5 或更新版本。旧版本无法读取含有计划说明的训练记录。

**Windows** 从系统托盘退出 Kaia，再运行 EXE 覆盖安装。使用 MSI 安装的用户可继续使用 MSI。也可从「设置 → 通用 → 应用更新」升级，客户端会自动验证更新签名。

**macOS** 退出 Kaia，打开 DMG，将 Kaia 拖入「应用程序」覆盖安装。已有客户端也可通过应用内更新下载并验证签名更新包。应用采用 ad-hoc 签名，未经 Apple 公证。

**iOS** 安装前需使用自己的 Apple 开发证书和覆盖目标设备的描述文件重新签名，并在设备上启用开发者模式。覆盖安装时请沿用原有应用标识和签名团队。

首次迁移共享 WebDAV 目录前，请先让各设备更新至兼容版本，并在同步设置中查看迁移预览。此仓库仅分发安装文件和发布说明，应用源码保存在独立的私有仓库。
