# Kaia v0.43.4

[查看发布说明](https://github.com/alexyutao/kaia-releases/releases/tag/v0.43.4) · [所有历史版本](https://github.com/alexyutao/kaia-releases/releases)

Kaia 的公开安装包可直接下载，无需登录 GitHub。本次更新适用于 macOS Apple Silicon 和 iOS ARM64。Windows x64 仍提供 v0.43.3。

| 平台 | 安装包 | 文件校验 |
| --- | --- | --- |
| Windows x64 · v0.43.3 | [下载 EXE（推荐）](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.3/Kaia_0.43.3_x64-setup.exe) · [下载 MSI](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.3/Kaia_0.43.3_x64_en-US.msi) | [SHA-256](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.3/SHA256SUMS-0.43.3.txt) |
| macOS Apple Silicon | [下载 DMG](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.4/Kaia_0.43.4_aarch64.dmg) | [SHA-256](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.4/SHA256SUMS-0.43.4-macos-arm64.txt) |
| iOS ARM64 | [下载未签名 IPA](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.4/Kaia_0.43.4_ios-arm64-unsigned.ipa) | [SHA-256](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.4/SHA256SUMS-0.43.4-ios-arm64.txt) |

## 本版变化

- 「设置 → 数据与同步 → 本机存储」直接显示当前占用和设备可用空间，保留刷新与两项自动维护偏好。
- 「高级设置 → 后台运行 → 本机空间维护」新增数据库空间回收、精简历史和清理重复同步临时文件，三项均默认关闭。回收数据库空间时需要临时空间。精简历史会删除过期工具全文和冗余执行快照，无法在应用内撤销。
- 填写 WebDAV 地址时会提示主机名中的空格和无效端口，保留路径中的合法空格。

## 安装与升级

**建议先备份本机数据。** 从 v0.43.3 之前的版本升级时，首次启动会将对话执行库升级到 v10。仅支持旧格式的客户端无法直接打开升级后的数据。

**Windows** 从系统托盘退出 Kaia，再运行 EXE 覆盖安装。使用 MSI 安装的用户可继续使用 MSI。也可从「设置 → 通用 → 应用更新」升级，客户端会自动验证更新签名。

**macOS** 退出 Kaia，打开 DMG，将 Kaia 拖入「应用程序」覆盖安装。已有客户端也可通过应用内更新下载并验证签名更新包。应用采用 ad-hoc 签名，未经 Apple 公证。

**iOS** 安装前需使用自己的 Apple 开发证书和覆盖目标设备的描述文件重新签名，并在设备上启用开发者模式。覆盖安装时请沿用原有应用标识和签名团队。

首次迁移共享 WebDAV 目录前，请先让各设备更新至兼容版本，并在同步设置中查看迁移预览。此仓库仅分发安装文件和发布说明，应用源码保存在独立的私有仓库。
