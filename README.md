# FCL-CE

FCL-CE 是一个 Android 上的 Minecraft Java 版启动器社区版，基于 FCL-Team 的 [Fold Craft Launcher](https://github.com/FCL-Team/FoldCraftLauncher) 构建，以 GPL-3.0 开源。

它使用标准的 Java 虚拟机运行 Minecraft Java 版，支持正版 Microsoft 登录、离线账户、版本与模组管理、自定义控制布局等完整功能。界面和下载逻辑沿用上游 FCL，玩家看到的是熟悉的启动器。

## 项目文档

- [SECURITY.md](SECURITY.md) — 安全策略：受支持版本、私下报告漏洞渠道、签名指纹与构建可验证性现状/路线图
- [CONTRIBUTING.md](CONTRIBUTING.md) — 贡献指南：PR、代码风格、AI 生成贡献政策
- [上游同步策略](docs/UPSTREAM_SYNC.md) — 如何跟进 FCL 上游的安全补丁与 bug 修复
- [功能透明度与下载风险说明](docs/TRANSPARENCY.md) — 离线翻译/冲突检测的隐私说明、游戏下载的合规定位与许可证状态
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — 第三方组件许可证清单
- [DMCA.md](DMCA.md) — 版权投诉处理渠道

## 特性

- **标准 Java 引擎**：通过内置或设备提供的 Java 运行时（JRE 8 / 17 / 21 / 25）运行 Minecraft Java 版，兼容性好。
- **完整的版本管理**：从官方源下载游戏，支持 Forge、Fabric、NeoForge、Quilt、LiteLoader、OptiFine 等加载器。
- **模组管理**：模组列表、简介、冲突提示与渲染器兼容提示。
- **自定义操控**：可编辑的触控布局与多种渲染器选项。
- **本地运行**：游戏文件与登录凭据只保存在用户设备上，不上传。

## 使用

1. 安装后授予存储权限。
2. 添加游戏版本、选择 Java 版本、下载游戏。
3. 选择账户并启动游戏。

## 运行环境

- Android 设备（arm64 / armeabi-v7a / x86 / x86_64）。
- 你自己合法拥有的 Minecraft: Java Edition。

本仓库**不包含**任何 Minecraft 游戏文件，也不会替你下载游戏本体。

## 法律声明 / Legal

> **NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
> 本项目未经 Mojang 或 Microsoft 批准，也与它们无关联。Minecraft 是 Mojang Synergies AB 的商标。

- 本仓库**不包含**任何 Minecraft 游戏本体文件（jar、资源、材质、音效、字体、官方模组）。游戏文件由用户通过自己的正版账号、从 Mojang 官方 CDN 下载到自己的设备；本启动器只是帮助管理这些文件，从不向其服务器上传，也不二次分发。
- **离线账户**仅为已拥有正版账号的玩家在无网络环境下临时使用而保留，不是绕过正版验证或免费游玩的途径。请通过 Microsoft 正版登录使用正版功能，并遵守 [Minecraft EULA](https://aka.ms/MinecraftEULA)。
- 启动器主体以 GPL-3.0 发布，完整保留上游 FCL-Team 及各方版权声明；第三方组件的许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 若你认为是权利方并希望就版权问题联系我，请按 [DMCA.md](DMCA.md) 中的渠道提出，我会及时处理。

## 来源

界面和下载逻辑来自 FCL-Team 的 [Fold Craft Launcher](https://github.com/FCL-Team/FoldCraftLauncher)，以 GPL-3.0 发布；其中经由它借用了 PojavLauncher 和 Boat 的部分代码。

## 许可

本项目以 **GPL-3.0** 发布，全文见仓库根目录的 LICENSE 文件。

你分发修改版时须遵守 GPL-3.0：随附源码、保留版权与许可证声明、衍生作品同样以 GPL-3.0 开源。第三方组件（JRE、LWJGL、JNA、Caciocavallo、Vulkan 驱动等）各自的许可证见 THIRD_PARTY_NOTICES.md。
