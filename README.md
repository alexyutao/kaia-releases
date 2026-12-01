# Kaia 发布

Kaia 的公开下载与更新分发仓库。这里提供发布说明和安装文件；应用源码保存在独立的私有仓库。下载公开文件无需 GitHub 登录或 GH_TOKEN。

## 当前版本

[Kaia v0.38.0 · Windows 后台同步与图片优化](https://github.com/alexyutao/kaia-releases/releases/tag/v0.38.0)

**[下载 Windows x64 v0.38.0 完整安装包](https://github.com/alexyutao/kaia-releases/releases/download/v0.38.0/Kaia_0.38.0_x64-setup.exe)**

[下载 macOS Apple Silicon v0.37.4 安装包](https://github.com/alexyutao/kaia-releases/releases/download/v0.37.4/Kaia_0.37.4_aarch64.dmg)

Windows v0.38.0 提供非阻塞后台同步、知识与 Skill 前置检索、按风格推荐穿搭，以及图片压缩、按需加载和旧图整理。可下载 EXE 或 MSI 手动覆盖升级，更新签名与校验值随发布提供，见 `SHA256SUMS-0.38.0.txt`。旧图片需在更新后的「设置 → 图片存储」中主动优化。

## 从旧版升级

先从系统托盘退出 Kaia，再运行安装包。已有用户选择原安装目录即可升级，应用标识与用户数据目录保持不变；无需手动替换单个主程序。

自 v0.36.0 起，本机执行记录库使用版本 8，以支持图检查点，业务数据保留。升级前可先导出备份；通过应用内更新安装时会创建升级快照。旧版程序无法直接打开升级后的执行记录库，如需回退，应使用升级前的备份。

其他版本、平台及附件见 [Releases](https://github.com/alexyutao/kaia-releases/releases)。旧的 v0.31.1 主程序手动替换版仍保留供历史查阅。

## 在线更新

已使用公开更新源的旧版可在「设置 → 通用 → 应用更新」检查、下载并验证在线更新。Windows 与 macOS 共用的应用内更新入口继续使用同时提供两平台安装包的 v0.37.4；本次 v0.38.0 先发布 Windows 下载版，通过上方 EXE 或发布页中的 MSI 手动安装。

仍使用私有更新源的旧版需先从上面的链接手动安装一次，之后即可使用公开更新源。

更新签名用于验证来源与完整性；本版未配置 Windows Authenticode 发布者证书，系统仍可能显示 SmartScreen 提示。

本仓库使用独立的提交历史与版本标签，应用源码不在此仓库分发。
