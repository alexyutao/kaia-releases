# Kaia 发布

Kaia 的公开下载与更新分发仓库。这里提供发布说明和安装文件，应用源码保存在独立的私有仓库。下载公开安装包无需 GitHub 登录。

## Windows 当前版本

[Kaia v0.43.2 · 轻量事项与训练积累](https://github.com/alexyutao/kaia-releases/releases/tag/v0.43.2)

**[下载 Windows x64 EXE 安装包](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.2/Kaia_0.43.2_x64-setup.exe)**

事项只需标题即可记录，训练按年、月、日展示积累。历史训练从原始对话自动恢复日期和实绩，保留替换、跳过及补做内容，并合并同次训练的重复记录。发布附件包含 MSI、更新签名、Windows 更新清单和 SHA-256 校验文件。

共享训练恢复记录的设备需要使用 0.43.2 或更新版本。同步暂停仅在当前运行期间有效，重启后恢复同步。

## 升级与同步迁移

先从系统托盘退出 Kaia，再覆盖安装。应用标识与用户数据目录保持不变。

首次启用新同步格式时，在“设置 → WebDAV 同步”查看迁移预览，程序会先备份本机数据库。**共享目录迁移后，各设备须使用支持新对象同步格式的构建。** 旧应用可以继续本地使用，更新后再核对离线修改。

## macOS 与 iOS

[Kaia v0.43.3 · 本机存储与浮动同步提示](https://github.com/alexyutao/kaia-releases/releases/tag/v0.43.3)

可在「设置 → 数据与同步 → 本机存储」分析空间占用。升级前建议备份，0.43.2 无法直接打开升级后的本机对话执行库。

macOS Apple Silicon 提供 DMG 和签名更新包。DMG 内的应用采用 ad-hoc 签名，未经过 Apple 公证。[下载 Apple Silicon DMG](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.3/Kaia_0.43.3_aarch64.dmg)

iOS ARM64 提供需自行签名的 IPA。安装使用覆盖目标设备的 Apple 开发描述文件，设备须开启开发者模式。[下载 iOS ARM64 IPA](https://github.com/alexyutao/kaia-releases/releases/download/v0.43.3/Kaia_0.43.3_ios-arm64-unsigned.ipa)

## 在线更新与验证

Windows x64 和 macOS Apple Silicon 可在“设置 → 通用 → 应用更新”检查、下载并验证签名更新。尚使用私有更新源的旧安装可先手动安装公开安装包，随后使用公开更新源。

更新签名用于验证更新包的来源和完整性。Windows 安装包可能显示系统的发布者提示。

历史安装包和完整说明见 [Releases](https://github.com/alexyutao/kaia-releases/releases)。本仓库使用独立提交历史，不分发私有应用源码。
