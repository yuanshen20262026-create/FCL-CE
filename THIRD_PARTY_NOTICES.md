# 第三方组件与许可证声明 / Third-Party Notices

FCL-CE 遵守各上游项目的许可证，完整保留其版权声明。本文件列出启动器内置/依赖的主要第三方组件及其许可证。各组件 jar/so 文件内亦附带其原始许可证与 NOTICE，本文件不构成对原许可证的替代。

## 启动器本体与上游

| 组件 | 来源 | 许可证 |
|---|---|---|
| Fold Craft Launcher (FCL) | https://github.com/FCL-Team/FoldCraftLauncher | GPL-3.0 |
| PojavLauncher（经 FCL 借用部分代码） | https://github.com/PojavLauncherTeam/PojavLauncher | GPL-3.0 及其原有条款 |
| Boat（经 FCL 借用部分代码） | 见 FCL 仓库声明 | 遵循其原有条款 |
| Starling / horizon（Rust 引擎） | https://github.com/horizon-rust/horizon | 遵循其项目许可证 |
| Starling Android 移植 | https://github.com/starling-client/starling | 遵循其项目许可证 |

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
| horizon / starling native 库 | Rust 引擎 native 部分 | 遵循 horizon/starling 项目许可证 |

## 字体、素材与皮肤

- 启动器 UI 使用开源图标与字体（如 Material Icons，Apache-2.0）。
- `assets/img/steve.png` 与 `alex.png` 为 Minecraft 默认角色外观的占位图，仅用于账户头像占位显示，版权归 Mojang Synergies AB；本项目不将其作为可分发素材宣传或再授权。

## 报告遗漏

如发现本文件遗漏或描述不准确的第三方组件版权信息，请通过仓库 Issues 提出，我会尽快核实并更正。
