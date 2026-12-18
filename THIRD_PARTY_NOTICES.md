# 第三方组件与许可证声明 / Third-Party Notices

FCL-CE 遵守各上游项目的许可证，完整保留其版权声明。本文件列出启动器内置/依赖的主要第三方组件及其许可证。各组件 jar/so 文件内亦附带其原始许可证与 NOTICE，本文件不构成对原许可证的替代。

> 本文件随 **v0.0.3** 更新：新增「v0.0.3 新增功能的组件与合规说明」一节。v0.0.2 的「启动器编译期依赖」与功能披露两节保留。

## 启动器本体与上游

| 组件 | 来源 | 许可证 |
|---|---|---|
| Fold Craft Launcher (FCL) | https://github.com/FCL-Team/FoldCraftLauncher | GPL-3.0 |
| PojavLauncher（经 FCL 借用部分代码） | https://github.com/PojavLauncherTeam/PojavLauncher | GPL-3.0 及其原有条款 |
| Boat（经 FCL 借用部分代码） | 见 FCL 仓库声明 | 遵循其原有条款 |

## 内置 Java 运行时与依赖

这些组件仅在用户设备本地解压运行，不上传、不二次分发游戏本体。

| 组件 | 版本 | 许可证 |
|---|---|---|
| Java 运行时 (JRE 8 / 17 / 21 / 25) | 随构建内置 | GNU GPL-2.0 with Classpath Exception（OpenJDK / Temurin） |
| LWJGL 3 | 3.3.3 / 3.4.1 | BSD-3-Clause |
| JNA (Java Native Access) | 5.13.0 – 5.19.1 | Apache-2.0 / LGPL-2.1（双许可） |
| Caciocavallo | 1.10 / 1.19.1-SNAPSHOT | MIT |
| unpack200 | 随 JRE 内置 | GNU GPL-2.0 with Classpath Exception |

## 启动器编译期依赖 / Compile-time libraries

以下为启动器自身编译时链接的 Java/Kotlin 库。它们在 **v0.0.1 之前即由上游 FCL 引入**，v0.0.2 的新功能只是复用，并非新增依赖；两者均为宽松许可证，与 GPL-3.0 兼容。

| 组件 | 版本 | 用途 | 许可证 |
|---|---|---|---|
| Gson | 2.10.1 | JSON 序列化/反序列化（配置、模组元数据、布局分享码） | Apache-2.0（https://github.com/google/gson） |
| tomlj | 1.1.1 | TOML 解析（`mods.toml` 模组元数据） | Apache-2.0（https://github.com/tomlj/tomlj） |

> 许可证依据：以上两项均由 Gradle 依赖坐标解析得到，POM 中声明为 Apache License 2.0。

## v0.0.2 新增功能的组件与合规说明 / v0.0.2 feature disclosure

为便于核查，逐项列出 v0.0.2 六个新功能所涉及的组件或系统 API，以及是否引入新的第三方依赖：

| 新功能 | 用到的组件 / API | 许可证 / 来源 | 是否新增第三方依赖 |
|---|---|---|---|
| 模组依赖图谱 2.0 | Gson、`tomlj`、`java.util.zip.ZipFile`、`java.nio.file`（解析 `fabric.mod.json` / `mods.toml` / `mcmod.info`） | Gson/tomlj 为 Apache-2.0；其余为 Java 标准库 | 否（均为既有依赖/标准库） |
| 按键布局分享码 | `android.util.Base64`、Gson | Android 平台 API、Gson（Apache-2.0） | 否 |
| 应用内合规面板 | 随包分发的 `assets/legal/compliance.txt`（本项目自编文本） | 本仓库自有内容 | 否 |
| 可验证构建与签名 | Android `PackageManager` / `Signature`、Java `MessageDigest`、BuildConfig 注入的构建信息 | Android 平台 API、Java 标准库、本项目构建脚本 | 否 |
| Java 智能推荐 | 项目自有代码（`JavaManager`、`VersionSetting`） | 本仓库自有代码 | 否 |
| 崩溃诊断报告 | BuildConfig、Android 平台 API（剪贴板/分享） | 本项目构建脚本、Android 平台 API | 否 |

**结论**：v0.0.2 未引入任何新的第三方库；新功能仅复用上游既有的 Apache-2.0 组件（Gson、tomlj）、Java/Android 平台 API 与本项目自有代码。本版同样不含任何 PolyForm Shield / LGPL 冲突组件，也不包含 Rust / Starling / horizon 相关 native 库。

## v0.0.3 新增功能的组件与合规说明 / v0.0.3 feature disclosure

| 新功能 | 用到的组件 / API | 许可证 / 来源 | 是否新增第三方依赖 |
|---|---|---|---|
| 崩溃日志可读化（诊断摘要与建议） | 本项目自有代码（日志模式匹配） | 本仓库自有代码 | 否 |
| 一键反馈包 | Android `FileProvider`、系统分享 `Intent` + 自有代码 | Android 平台 API | 否 |
| 安装前环境校验 | `android.os.StatFs`、`java.nio.file` | Android 平台 API / Java 标准库 | 否 |
| 原子化写入 | `java.nio.file.ATOMIC_MOVE` | Java 标准库 | 否 |
| 模组导入版本校验 | 复用既有模组元数据解析 | 上游既有 | 否 |
| 渲染器-模组联动预警 | 复用 `renderer_compat.json` 规则表 | 本仓库自有内容 | 否 |

**结论**：v0.0.3 未引入任何新的第三方库；新增功能仅由本项目自有代码与 Android/Java 平台 API 实现，继续保持 GPL-3.0 兼容，不含 PolyForm Shield / LGPL 冲突组件。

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
| SDL2 / SDL3 | 输入与窗口层 | zlib（SDL） |

## 字体、素材与皮肤

- 启动器 UI 使用开源图标与字体（如 Material Icons，Apache-2.0）。
- `assets/img/steve.png` 与 `alex.png` 为 Minecraft 默认角色外观的占位图，仅用于账户头像占位显示，版权归 Mojang Synergies AB；本项目不将其作为可分发素材宣传或再授权。

## 报告遗漏

如发现本文件遗漏或描述不准确的第三方组件版权信息，请通过仓库 Issues 提出，我会尽快核实并更正。
