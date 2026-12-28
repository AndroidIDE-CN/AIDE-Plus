<p align="center">
  <img src="assets/icon.png" width="96" alt="AIDE+ 图标">
</p>

<h1 align="center">AIDE+</h1>

<p align="center">在 Android 手机和平板上编写、构建、调试应用的开发环境</p>

<p align="center">
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/releases/latest"><img src="https://img.shields.io/github/v/release/AndroidIDE-CN/AIDE-Plus?include_prereleases&label=release" alt="最新版本"></a>
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/releases"><img src="https://img.shields.io/github/downloads/AndroidIDE-CN/AIDE-Plus/total" alt="下载次数"></a>
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus"><img src="https://img.shields.io/github/stars/AndroidIDE-CN/AIDE-Plus?style=flat" alt="Star 数"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20arm64-3DDC84" alt="Android 8.0 及以上，arm64">
</p>

<p align="center"><b>简体中文</b> · <a href="README_en.md">English</a></p>

<p align="center">
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/releases/latest">下载</a> ·
  <a href="https://aide.eu.org/">官网</a> ·
  <a href="https://androidide-cn.github.io/plus.androidide.cn/">使用文档</a> ·
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus-Plugins">插件</a> ·
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/issues">反馈问题</a>
</p>

AIDE+ 是在 AIDE 基础上继续开发的 Android IDE，直接运行在手机和平板上，不需要电脑。打开一个 Gradle 项目，编辑 Java、Kotlin 或 C/C++ 代码，点运行，就能在本机构建并安装 APK。它也能打开 Python、Node.js、Go、Rust、PHP、Dart / Flutter 项目，并在内置的 Linux 环境里运行。

本仓库用来发布安装包和收集反馈，不包含源代码，原因见[关于源代码](#关于源代码)。

## 界面预览

| 首页与最近项目 | 从模板新建项目 | 编辑代码 |
|:---:|:---:|:---:|
| <a href="assets/screenshots/home.png"><img src="assets/screenshots/home.png" width="240" alt="首页与最近项目"></a> | <a href="assets/screenshots/templates.png"><img src="assets/screenshots/templates.png" width="240" alt="从模板新建项目"></a> | <a href="assets/screenshots/editor.png"><img src="assets/screenshots/editor.png" width="240" alt="编辑代码"></a> |

| 预览布局 | 可视化布局设计器 | 内置终端 |
|:---:|:---:|:---:|
| <a href="assets/screenshots/preview.png"><img src="assets/screenshots/preview.png" width="240" alt="预览布局"></a> | <a href="assets/screenshots/designer.png"><img src="assets/screenshots/designer.png" width="240" alt="可视化布局设计器"></a> | <a href="assets/screenshots/terminal.png"><img src="assets/screenshots/terminal.png" width="240" alt="内置终端"></a> |

| 插件仓库 | 工具链管理 | 图标库 |
|:---:|:---:|:---:|
| <a href="assets/screenshots/plugins.png"><img src="assets/screenshots/plugins.png" width="240" alt="插件仓库"></a> | <a href="assets/screenshots/toolchain.png"><img src="assets/screenshots/toolchain.png" width="240" alt="工具链管理"></a> | <a href="assets/screenshots/icons.png"><img src="assets/screenshots/icons.png" width="240" alt="图标库"></a> |

点图可查看原图，界面可能随版本变化。

平板横屏：

![平板横屏的编辑界面](assets/screenshots/tablet.png)

**处理项目图片**：在文件列表中点开图片即可预览。若错误列表提示图片后缀与内容不符，可以改后缀保留原图，也可以在支持转换时保留文件名、重新编码图片。改后缀后，记得更新代码或网页里写死的文件名。

## 下载安装

设备要求：Android 8.0 及以上，arm64-v8a 处理器。

到[官网](https://aide.eu.org/)或 [Releases](https://github.com/AndroidIDE-CN/AIDE-Plus/releases/latest) 下载。每个版本有三个安装包，功能相同，只是包名不同，可以同时安装：

| 文件名结尾 | 说明 |
|---|---|
| `io.github.zeroaicy.aide.apk` | **推荐**，一般只需要这一个 |
| `io.github.zeroaicy.aide.beta.apk` | 应用名为“AIDE+(Beta)”，适合先试新版本 |
| `io.github.zeroaicy.aide1.apk` | 共存版，适合再装一份 |

首次启动按向导授予权限、安装构建工具，然后在首页新建项目、打开本地项目或克隆 Git 仓库。以后可以在应用内检查更新，下载后会自动校验安装包。

> [!NOTE]
> 目前发布的都是 alpha 版本，更新较快。重要项目请用 Git 或应用内的项目备份另存一份。

<details>
<summary>手动校验安装包</summary>

- 文件的 SHA-256 见每个版本附件里的 `SHA256SUMS.txt`。
- 官方签名证书的 SHA-256：`2e2218dc354cb98ef76aca5e381fba23a53dd8d031fc79b7ff53059c93bac342`

</details>

## 主要功能

### 编辑与预览

- 语法高亮、代码折叠、粘性滚动、括号配对、书签、本地历史和软换行，几十 MB 的文件也能打开。
- 编辑区上方的快捷工具栏、符号栏和快捷键都可以自定义；接上实体键盘可以用常见的编辑快捷键。
- 智能缩进：Python、Lua、Go、Rust、TypeScript、Shell 等按各自的语法换行缩进，也可以用 Ruff、Prettier、StyLua 等外部工具格式化。
- 布局 XML 可以实时预览，也可以用可视化设计器编辑；Jetpack Compose、SwiftUI、Markdown、HTML 和矢量图也有预览，点编辑器右上角的图标在代码与预览之间切换。
- 平板等大屏会按窗口尺寸重排界面，代码与预览可以左右分屏。

### 代码分析

- Java 与 Kotlin：补全、实时错误、快速修复、参数提示、内联提示和格式化。
- 跳转、查找用法和重命名在 Java 与 Kotlin 之间互通；还有查找实现、调用层次、类型层次、移动类、修改签名、内联方法等。
- “搜索与跳转”可以按名称找文件、类和符号，也能搜索项目里的文字。
- XML、Gradle、AIDL、CMake、C/C++ 也有补全、错误检查或跳转。
- Python、TypeScript / JavaScript、Go、Rust、PHP、Dart / Flutter、Swift、Lua 的语言服务由官方插件提供。

### 构建

- 读取 Groovy 与 Kotlin DSL 的 Gradle 项目，支持版本目录、多模块、构建变体、Maven 依赖和依赖树。
- 使用 aapt2 与 D8 / R8，支持 Java / Kotlin 混编、KSP、注解处理器、ViewBinding、DataBinding、Jetpack Compose 和核心库脱糖。
- 支持 CMake 与 ndk-build；NDK（r17 至 r31，另有 OLLVM 插件）、CMake、SDK 构建工具和 LLVM 可在工具链管理里下载。
- 可以生成 APK、AAR 和 JAR，安装 Android App Bundle 插件后还能生成 AAB。
- 构建切到后台也会继续，通知栏显示进度；各种下载集中在下载管理里，可以暂停、继续和重试。

> [!NOTE]
> AIDE+ 用自己的构建流程编译 Gradle 项目，不运行 Gradle 插件，遇到不会执行的插件会提示。需要完整的 Gradle 时，可以改为在内置的 Linux 环境里执行 Gradle 任务。

### 调试与日志

- 断点调试：Android 9 及以上可以调试任意可调试变体，Java 与 Kotlin 都行，支持条件断点、异常断点、单步、查看和修改变量、计算表达式。
- LogCat：有浏览器页和悬浮窗两种形式，可经 root、Shizuku 或应用自身的日志通道读取，支持 Android Studio 的筛选写法，如 `tag:`、`package:mine`、`level:`。

### 终端与脚本项目

- 内置终端可以使用系统 Shell、Termux 环境，以及 Ubuntu、Debian、Arch Linux，不需要 root。
- Python、Node.js、Go、Rust、PHP、Dart / Flutter 项目可以直接打开，点运行就会在所选环境里执行，缺少依赖时先安装。
- 运行 Vite、Flutter Web、PHP 等开发服务器后，可以在编辑器里打开网页预览。

### AI 助手

- 可接入 OpenAI 兼容、OpenAI Responses、Anthropic 和 Gemini 接口，需要自备接口地址和密钥。可以保存多份模型配置，轮流使用或在失败时自动换下一个。
- 能读取、搜索和修改当前项目，修改前显示差异，改动可以撤回；写入和执行命令默认先征得同意。
- 支持图片与文档附件、技能、远程 MCP、子代理和长期记忆，对话可以导出。AIDE+ 也可以作为本机 MCP 服务，供 Claude Code、Codex 等客户端使用。

### 插件与工具

- 支持用 Java 或 Lua 编写插件，可以添加项目模板、构建步骤、预览、语言支持、编辑器动作和 AI 工具。
- 官方插件包括各语言的语言服务、App Bundle、Python for Android、libGDX 预览、Mermaid、radare2、Vineflower 反编译、PDF / SQLite / 音视频预览、SSH 与 SFTP，以及 StringFog、BlackObfuscator、DexVMP、DPT Shell 等应用保护工具。
- 另有 Git 管理、APK 分析、分包合并、反编译、资源与多语言管理、图标库、Material 配色、Java 转 Kotlin 等工具，以及 Java、JavaScript、网页与 Android 的交互式课程。

界面语言：简体中文、English、Deutsch、Português、Português (Brasil)。

### 下个版本

下面这些已经做好，还没有随安装包发布：

- 误删的文件和项目可以撤销，7 天内能在“最近删除”里找回；没保存就退出的修改，下次打开文件时会恢复。
- 编辑区上方的查找栏，以及先预览再写入的“在项目内替换”。
- 设置、快捷键、主题与 AI 配置的备份与恢复。
- Kotlin 控制台项目模板，Kotlin 的修改签名、提取方法和内联变量。
- 注入日志：给应用加上日志记录，使用者可以把日志以文件发给你。
- 平板上文件面板与 AI 助手固定显示在编辑区旁边。

## 相关仓库

| 仓库 | 内容 |
|---|---|
| [AIDE-Plus-Plugins](https://github.com/AndroidIDE-CN/AIDE-Plus-Plugins) | 官方与社区插件、插件开发文档和示例 |
| [AIDE-Plus-Translations](https://github.com/AndroidIDE-CN/AIDE-Plus-Translations) | 界面翻译，欢迎补充新的语言 |
| [AIDE-Plus-NDK](https://github.com/AndroidIDE-CN/AIDE-Plus-NDK)、[CMake](https://github.com/AndroidIDE-CN/AIDE-Plus-CMake)、[SDK](https://github.com/AndroidIDE-CN/AIDE-Plus-SDK)、[LLVM](https://github.com/AndroidIDE-CN/AIDE-Plus-LLVM)、[Tools](https://github.com/AndroidIDE-CN/AIDE-Plus-Tools) | 应用内下载的 arm64 原生工具链与组件 |
| [plus.androidide.cn](https://github.com/AndroidIDE-CN/plus.androidide.cn) | 使用文档（[在线阅读](https://androidide-cn.github.io/plus.androidide.cn/)） |

## 反馈与交流

- 问题和建议请提交到 [Issues](https://github.com/AndroidIDE-CN/AIDE-Plus/issues)，并写明 AIDE+ 版本、设备型号、Android 版本和复现步骤。
- 使用上的讨论可以到 [Discussions](https://github.com/AndroidIDE-CN/AIDE-Plus/discussions)。
- QQ 群：487145957、1002980489（[加群链接](https://qm.qq.com/q/W0WJq5qne2)）
- [QQ 频道](https://pd.qq.com/s/auq589py2)

## 关于源代码

本项目曾以 AGPLv3 协议开源，希望大家能自由查看、修改和学习代码。后来有个人和组织在未遵守协议的情况下使用本仓库的代码，并用虚拟机保护（VMP）等手段加固 DEX，以规避公开源代码的义务。因此源代码不再公开，本仓库只发布编译后的 APK。

任何基于历史 AGPL 版本的衍生作品，仍然必须：

1. 完全公开修改后的源代码；
2. 明确声明代码来源；
3. 保持相同的 AGPLv3 协议。

## 致谢

### 项目成员

- [墨凡尘轩](https://github.com/ZeroAicy)：项目创始人
- [烂泥扶上墙](https://github.com/eirv)、[原罪](https://github.com/greglee0)、[0047ol](https://github.com/0047ol)、[梔锿-雨桐](https://iyutong.cn)、[hujiayucc](https://github.com/hujiayucc)、[yzjdev](https://github.com/yzjdev)、[myfz-2002](https://github.com/myfz-2002)：项目合作者
- [不知者来此](https://github.com/dev-bz)：提供了帮助

### 开源项目

AIDE+ 集成或参考了许多开源项目，主要有：

- 集成：[Termux](https://github.com/termux/termux-app)、[uProot](https://github.com/wahyuzero/uproot)、[PRoot](https://github.com/termux/proot)、[Cortex](https://github.com/ssfuisu/cortex)、[LayoutDesigner](https://github.com/kkaHeng/LayoutDesigner)、[ARSCLib](https://github.com/REAndroid/ARSCLib)、[dex2jar](https://github.com/pxb1988/dex2jar)、[tree-sitter](https://github.com/tree-sitter/tree-sitter)、[AboutLibraries](https://github.com/mikepenz/AboutLibraries)
- 官方插件使用：[StringFog](https://github.com/MegatronKing/StringFog)、[BlackObfuscator](https://github.com/CodingGay/BlackObfuscator)、[nmmp](https://github.com/maoabc/nmmp)、[dpt-shell](https://github.com/luoyesiqiu/dpt-shell)、[Vineflower](https://github.com/Vineflower/vineflower)、[radare2](https://github.com/radareorg/radare2)
- 借鉴或参考：[AndroidIDE](https://github.com/AndroidIDEOfficial/AndroidIDE)、[CodeAssist](https://github.com/tyron12233/CodeAssist)、AIDE Pro、[MaterialKolor](https://github.com/jordond/MaterialKolor)、[multi-file-kotlin-converter-plugin](https://github.com/PandoraMedia/multi-file-kotlin-converter-plugin)、[j2k-vscode](https://github.com/Kotlin/j2k-vscode)、[r2droid](https://github.com/wsdx233/r2droid)、[linuxdeploy](https://github.com/meefik/linuxdeploy)、[Xed-Editor](https://github.com/Xed-Editor/Xed-Editor)、[Android Code Studio](https://github.com/AndroidCSOfficial/android-code-studio)

完整的第三方许可清单见应用内的“设置 › 关于 › 第三方许可”。如果这里漏了你或你的项目，请联系我们补上。
