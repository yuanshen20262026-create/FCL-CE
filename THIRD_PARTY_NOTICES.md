# 第三方组件与许可证声明 / Third-Party Notices

FCL-CE 遵守各上游项目的许可证，完整保留其版权声明。本文件列出启动器内置/依赖的主要第三方组件及其许可证。各组件 jar/so 文件内亦附带其原始许可证与 NOTICE，本文件不构成对原许可证的替代。

## 启动器本体与上游

| 组件 | 来源 | 许可证 |
|---|---|---|
| Fold Craft Launcher (FCL) | https://github.com/FCL-Team/FoldCraftLauncher | GPL-3.0 |
| PojavLauncher（经 FCL 借用部分代码） | https://github.com/PojavLauncherTeam/PojavLauncher | GPL-3.0 及其原有条款 |
| Boat（经 FCL 借用部分代码） | 见 FCL 仓库声明 | 遵循其原有条款 |
| horizon（Rust 引擎本体） | https://github.com/horizon-rust/horizon | GNU LGPL-3.0（与 GPL-3.0 兼容） |
| Starling Android 移植 | https://github.com/starling-client/starling | PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0（非 GPL 兼容，详见文末说明） |

## 内置 Java 运行时与依赖

这些组件仅在用户设备本地解压运行，不上传、不二次分发游戏本体。

| 组件 | 版本 | 许可证 |
|---|---|---|
| Java 运行时 (JRE 8 / 17 / 21 / 25) | 随构建内置 | GNU GPL-2.0 with Classpath Exception（OpenJDK / Temurin） |
| LWJGL 3 | 3.3.3 / 3.4.1 | BSD-3-Clause |
| JNA (Java Native Access) | 5.13.0 – 5.19.1 | Apache-2.0 / LGPL-2.1（双许可） |
| Caciocavallo | 1.10 / 1.19.1-SNAPSHOT | MIT |
| unpack200 | 随 JRE 内置 | GNU GPL-2.0 with Classpath Exception |

## 内置 native 库

| 组件 | 说明 | 许可证 |
|---|---|---|
| ANGLE (libEGL_angle / libGLESv2_angle) | OpenGL ES 转换层 | BSD-3-Clause（Google/ANGLE） |
| gl4es (libgl4es_114) | OpenGL 兼容层 | MIT（ptitSeb） |
| VGPU (libvgpu) | 图形兼容层 | 遵循其项目许可证 |
| Turnip Vulkan 驱动 (libvulkan_freedreno) | 开源 Mesa 驱动 | MIT（Mesa 3D） |
| Khronos timeline semaphore 层 | Vulkan 兼容层 | Apache-2.0（Khronos） |
| libc++_shared | C++ 标准库 | Apache-2.0 with LLVM exception |
| discord-rpc | Discord 富状态 | MIT（discord-rpc 项目） |
| horizon native 库（libhorizon_android / libhorizon_prepare） | Rust 引擎本体 native 部分 | GNU LGPL-3.0（与 GPL-3.0 兼容） |
| Starling native 库（libstarling_java / libstarling_javac 及 Android 移植层） | Rust 引擎 Android 移植 native 部分 | PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0（非 GPL 兼容，详见文末说明） |

## 字体、素材与皮肤

- 启动器 UI 使用开源图标与字体（如 Material Icons，Apache-2.0）。
- `assets/img/steve.png` 与 `alex.png` 为 Minecraft 默认角色外观的占位图，仅用于账户头像占位显示，版权归 Mojang Synergies AB；本项目不将其作为可分发素材宣传或再授权。

## Rust 引擎许可证兼容性说明

本节如实说明已核实的引擎许可证事实，供分发者与使用者判断合规风险。

- **horizon 引擎本体**（horizon-rust/horizon）以 **GNU LGPL-3.0** 发布（仓库根 LICENSE 为 LGPLv3 全文）。LGPL-3.0 与 GPL-3.0 兼容：在保留声明、提供对应源码并允许修改的前提下，可纳入 GPL-3.0 项目分发。
- **Starling Android 移植**（starling-client/starling）的根 LICENSE 为 **PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0**，GitHub 将其识别为自定义许可（NOASSERTION）。这是一套 source-available（非 OSI 开源）条款，包含 Noncompete 限制，并要求下游沿用同一条款、不得以其他条款转授。这些条款与 GPL-3.0 第 10 节「不得施加额外限制」及衍生作品须整体 GPL-3.0 的要求存在冲突，**严格意义上与 GPL-3.0 不兼容**。
- 需要同时说明：Starling 的 Additional Terms §1a 将分界提交 `97dd365` **之前**的既有代码（含其内置的 horizon 部分）排除在该套条款之外，这部分仍按当时的 **MIT 许可证**（见上游 `LICENSES/MIT-Horizon.txt`）提供；MIT 与 GPL-3.0 兼容。冲突主要集中在 Starling 移植层自身新增、受 Shield 约束的代码。
- 本项目的 Rust 引擎 native 库（`libhorizon_android.so`、`libhorizon_prepare.so`、`libstarling_java.so`、`libstarling_javac.so` 等）随 APK 一并分发，属于同一作品的一部分。因此上述许可证差异对「本项目整体以 GPL-3.0 发布」的表述构成实际风险点。

**处理态度**：本项目无意侵犯任何上游权利。分发、再打包或商用前，请自行评估上述许可证冲突并咨询法律意见。若你是相关权利方并认为本项目的分发方式需要调整，请通过 [DMCA.md](DMCA.md) 中的渠道联系，我会及时响应并按要求处理（包括移除相关组件）。若你是分发者并希望规避风险，可仅启用 LGPL/MIT 兼容的引擎部分，或取得 Starling 权利方的书面授权。

## 报告遗漏

如发现本文件遗漏或描述不准确的第三方组件版权信息，请通过仓库 Issues 提出，我会尽快核实并更正。
