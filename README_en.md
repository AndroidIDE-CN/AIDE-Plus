<p align="center">
  <img src="assets/icon.png" width="96" alt="AIDE+ icon">
</p>

<h1 align="center">AIDE+</h1>

<p align="center">An IDE for writing, building and debugging apps on Android phones and tablets</p>

<p align="center">
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/releases/latest"><img src="https://img.shields.io/github/v/release/AndroidIDE-CN/AIDE-Plus?include_prereleases&label=release" alt="Latest release"></a>
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/releases"><img src="https://img.shields.io/github/downloads/AndroidIDE-CN/AIDE-Plus/total" alt="Downloads"></a>
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus"><img src="https://img.shields.io/github/stars/AndroidIDE-CN/AIDE-Plus?style=flat" alt="Stars"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20%C2%B7%20arm64-3DDC84" alt="Android 8.0 or later, arm64">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<p align="center">
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/releases/latest">Download</a> ·
  <a href="https://aide.eu.org/">Website</a> ·
  <a href="https://androidide-cn.github.io/plus.androidide.cn/">Documentation</a> ·
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus-Plugins">Plugins</a> ·
  <a href="https://github.com/AndroidIDE-CN/AIDE-Plus/issues">Report a problem</a>
</p>

AIDE+ is an Android IDE that continues the development of AIDE. It runs directly on phones and tablets, so you don't need a computer. Open a Gradle project, edit Java, Kotlin or C/C++ code and tap Run to build and install the APK on the same device. It also opens Python, Node.js, Go, Rust, PHP and Dart / Flutter projects and runs them in a built-in Linux environment.

This repository hosts the releases and collects feedback. It does not contain the source code; see [About the source code](#about-the-source-code).

## Screenshots

| Home and recent projects | Start from a template | Edit code |
|:---:|:---:|:---:|
| <a href="assets/screenshots/home.png"><img src="assets/screenshots/home.png" width="240" alt="Home and recent projects"></a> | <a href="assets/screenshots/templates.png"><img src="assets/screenshots/templates.png" width="240" alt="Start from a template"></a> | <a href="assets/screenshots/editor.png"><img src="assets/screenshots/editor.png" width="240" alt="Edit code"></a> |

| Preview a layout | Visual layout designer | Built-in terminal |
|:---:|:---:|:---:|
| <a href="assets/screenshots/preview.png"><img src="assets/screenshots/preview.png" width="240" alt="Preview a layout"></a> | <a href="assets/screenshots/designer.png"><img src="assets/screenshots/designer.png" width="240" alt="Visual layout designer"></a> | <a href="assets/screenshots/terminal.png"><img src="assets/screenshots/terminal.png" width="240" alt="Built-in terminal"></a> |

| Plugin repository | Toolchain manager | Icon library |
|:---:|:---:|:---:|
| <a href="assets/screenshots/plugins.png"><img src="assets/screenshots/plugins.png" width="240" alt="Plugin repository"></a> | <a href="assets/screenshots/toolchain.png"><img src="assets/screenshots/toolchain.png" width="240" alt="Toolchain manager"></a> | <a href="assets/screenshots/icons.png"><img src="assets/screenshots/icons.png" width="240" alt="Icon library"></a> |

Select an image to view it at full size. The interface may vary by version.

Tablet in landscape:

![The editor on a tablet in landscape](assets/screenshots/tablet.png)

**Working with images:** Tap an image in the file list to preview it. If the error list reports a format mismatch, rename the extension to keep the original image data, or convert the image when supported to keep the filename. After renaming, update any references that include the old extension.

## Download

Requirements: Android 8.0 or later on an arm64-v8a device.

Get the APK from the [website](https://aide.eu.org/) or [Releases](https://github.com/AndroidIDE-CN/AIDE-Plus/releases/latest). Each version comes as three packages. They have the same features and differ only in package name, so they can be installed side by side:

| File name ends with | Notes |
|---|---|
| `io.github.zeroaicy.aide.apk` | **Recommended**; most people need only this one |
| `io.github.zeroaicy.aide.beta.apk` | Named "AIDE+(Beta)", for trying a new version first |
| `io.github.zeroaicy.aide1.apk` | For keeping an extra copy installed |

On first start, a setup guide asks for permissions and installs the build tools. Then create a project, open a local one or clone a Git repository from the home screen. Later updates can be downloaded in the app, which verifies the package for you.

> [!NOTE]
> All current releases are alpha versions and change quickly. Keep a copy of important projects with Git or the in-app project backup.

<details>
<summary>Verify a package manually</summary>

- The SHA-256 of each file is in `SHA256SUMS.txt`, attached to every release.
- SHA-256 of the official signing certificate: `2e2218dc354cb98ef76aca5e381fba23a53dd8d031fc79b7ff53059c93bac342`

</details>

## Features

### Editing and preview

- Syntax highlighting, code folding, sticky scroll, bracket matching, bookmarks, local history and soft wrap. Files of tens of megabytes can be opened.
- The quick toolbar above the editor, the symbol bar and keyboard shortcuts are customizable. Common editing shortcuts work with a hardware keyboard.
- Smart indentation follows the syntax of Python, Lua, Go, Rust, TypeScript, shell and other languages. External tools such as Ruff, Prettier and StyLua can format code.
- Layout XML has a live preview and a visual designer. Jetpack Compose, SwiftUI, Markdown, HTML and vector drawables have previews too. The icons at the top right of the editor switch between code and preview.
- A find bar sits above the editor, and project-wide replace lists every change before anything is written.
- Deleted files and projects can be restored, for 7 days from Recently deleted. Edits that were not saved before the app closed come back when you open the file again.
- On tablets and other large screens the interface adapts to the window size: the file panel and the AI assistant stay docked beside the editor, and code and preview can be shown side by side.

### Code intelligence

- Java and Kotlin: completion, live errors, quick fixes, parameter info, inlay hints and formatting.
- Navigation, find usages and rename work across Java and Kotlin. Find implementations, call hierarchy, type hierarchy, move class, change signature, extract method and inline are also available.
- Search and Go to finds files, classes and symbols by name, and text in the project.
- Completion, error checking or navigation for XML, Gradle, AIDL, CMake and C/C++.
- Official plugins add language servers for Python, TypeScript / JavaScript, Go, Rust, PHP, Dart / Flutter, Swift and Lua.

### Build

- Reads Gradle projects in Groovy and Kotlin DSL, with version catalogs, multiple modules, build variants, Maven dependencies and a dependency tree.
- Uses aapt2 and D8 / R8, and supports mixed Java / Kotlin, KSP, annotation processors, ViewBinding, DataBinding, Jetpack Compose and core library desugaring.
- Supports CMake and ndk-build. The toolchain manager downloads the NDK (r17 to r31, with an optional OLLVM plugin), CMake, SDK build tools and LLVM.
- Produces APK, AAR and JAR files, and AAB files with the Android App Bundle plugin.
- Builds continue in the background with progress in a notification. The download manager can pause, resume and retry downloads.

> [!NOTE]
> AIDE+ compiles Gradle projects with its own build pipeline. It does not run Gradle plugins and tells you about the ones it skips. When you need full Gradle, you can run Gradle tasks in the built-in Linux environment instead.

### Debugging and logs

- Breakpoint debugging: on Android 9 or later, any debuggable variant can be debugged, in Java and Kotlin, with conditional and exception breakpoints, stepping, viewing and changing variables, and expression evaluation.
- Logcat: available as a browser page and a floating window. It reads logs through root, Shizuku or the app's own log channel and accepts Android Studio filter syntax such as `tag:`, `package:mine` and `level:`.

### Terminal and script projects

- The built-in terminal offers the system shell, and Ubuntu, Debian and Arch Linux, without root.
- With the SSH plugin, you can connect to other environments on the device, such as Termux, and use their terminal, builds and language servers.
- Python, Node.js, Go, Rust, PHP and Dart / Flutter projects open directly. Tapping Run runs them in the environment you choose and installs missing dependencies first.
- Create a Kotlin console project and tap Run to type input and read output in the terminal.
- After starting a development server such as Vite, Flutter Web or PHP, you can open a preview of the page in the editor.

### AI assistant

- Connects to OpenAI-compatible, OpenAI Responses, Anthropic and Gemini APIs. You provide the endpoint and key. Several model configurations can be saved and used in turn, or as a fallback when one fails.
- Reads, searches and edits the current project. Edits are shown as a diff first and can be undone; writing files and running commands ask for permission by default.
- Supports image and document attachments, skills, remote MCP servers, subagents and long-term memory. Conversations can be exported. AIDE+ can also act as a local MCP server for clients such as Claude Code and Codex.

### Plugins and tools

- Plugins are written in Java or Lua and can add project templates, build steps, previews, language support, editor actions and AI tools.
- Official plugins include the language servers, App Bundle, Python for Android, libGDX preview, Mermaid, radare2, the Vineflower decompiler, PDF / SQLite / audio and video previews, SSH Shell, and app protection tools such as StringFog, BlackObfuscator, DexVMP and DPT Shell.
- Other tools: Git, APK analysis, split APK merging, decompiling, resource and translation management, an icon library, Material color schemes and Java-to-Kotlin conversion, plus interactive courses for Java, JavaScript, web and Android.
- Log injection: adds logging to an app so that the people using it can send you the log as a file.
- Settings, shortcuts, themes and AI configuration can be backed up and restored.

Interface languages: Simplified Chinese, English, German, Portuguese and Brazilian Portuguese.

## Related repositories

| Repository | Content |
|---|---|
| [AIDE-Plus-Plugins](https://github.com/AndroidIDE-CN/AIDE-Plus-Plugins) | Official and community plugins, plugin development docs and examples |
| [AIDE-Plus-Translations](https://github.com/AndroidIDE-CN/AIDE-Plus-Translations) | Interface translations; new languages are welcome |
| [AIDE-Plus-NDK](https://github.com/AndroidIDE-CN/AIDE-Plus-NDK), [CMake](https://github.com/AndroidIDE-CN/AIDE-Plus-CMake), [SDK](https://github.com/AndroidIDE-CN/AIDE-Plus-SDK), [LLVM](https://github.com/AndroidIDE-CN/AIDE-Plus-LLVM), [Tools](https://github.com/AndroidIDE-CN/AIDE-Plus-Tools) | Native arm64 toolchains and components downloaded by the app |
| [plus.androidide.cn](https://github.com/AndroidIDE-CN/plus.androidide.cn) | User documentation ([read online](https://androidide-cn.github.io/plus.androidide.cn/)) |

## Feedback and community

- Report problems and suggestions in [Issues](https://github.com/AndroidIDE-CN/AIDE-Plus/issues). Include the AIDE+ version, device model, Android version and steps to reproduce.
- Use [Discussions](https://github.com/AndroidIDE-CN/AIDE-Plus/discussions) for questions about using the app.
- QQ group: 487145957 ([join link](https://qm.qq.com/q/W0WJq5qne2))
- [QQ channel](https://pd.qq.com/s/auq589py2)

## About the source code

This project used to be open source under AGPLv3, so that everyone could read, modify and learn from the code. Some individuals and organizations then used the code without following the license, and hardened their DEX files with virtual machine protection (VMP) and similar techniques to avoid disclosing their source. For this reason the source code is no longer public, and this repository only hosts compiled APKs.

Any derivative work based on the historical AGPL versions must still:

1. fully disclose its modified source code;
2. clearly attribute the original codebase;
3. keep the same AGPLv3 license.

## Credits

### People

- [墨凡尘轩](https://github.com/ZeroAicy): project founder
- [烂泥扶上墙](https://github.com/eirv), [原罪](https://github.com/greglee0), [0047ol](https://github.com/0047ol), [梔锿-雨桐](https://iyutong.cn), [hujiayucc](https://github.com/hujiayucc), [yzjdev](https://github.com/yzjdev), [myfz-2002](https://github.com/myfz-2002): project collaborators
- [不知者来此](https://github.com/dev-bz): provided assistance

### Open-source projects

AIDE+ integrates or draws on many open-source projects, mainly:

- Integrated: [Termux](https://github.com/termux/termux-app), [uProot](https://github.com/wahyuzero/uproot), [PRoot](https://github.com/termux/proot), [Cortex](https://github.com/ssfuisu/cortex), [LayoutDesigner](https://github.com/kkaHeng/LayoutDesigner), [ARSCLib](https://github.com/REAndroid/ARSCLib), [dex2jar](https://github.com/pxb1988/dex2jar), [tree-sitter](https://github.com/tree-sitter/tree-sitter), [AboutLibraries](https://github.com/mikepenz/AboutLibraries)
- Used by official plugins: [StringFog](https://github.com/MegatronKing/StringFog), [BlackObfuscator](https://github.com/CodingGay/BlackObfuscator), [nmmp](https://github.com/maoabc/nmmp), [dpt-shell](https://github.com/luoyesiqiu/dpt-shell), [Vineflower](https://github.com/Vineflower/vineflower), [radare2](https://github.com/radareorg/radare2)
- Code or ideas borrowed from: [AndroidIDE](https://github.com/AndroidIDEOfficial/AndroidIDE), [CodeAssist](https://github.com/tyron12233/CodeAssist), AIDE Pro, [MaterialKolor](https://github.com/jordond/MaterialKolor), [multi-file-kotlin-converter-plugin](https://github.com/PandoraMedia/multi-file-kotlin-converter-plugin), [j2k-vscode](https://github.com/Kotlin/j2k-vscode), [r2droid](https://github.com/wsdx233/r2droid), [linuxdeploy](https://github.com/meefik/linuxdeploy), [Xed-Editor](https://github.com/Xed-Editor/Xed-Editor), [Android Code Studio](https://github.com/AndroidCSOfficial/android-code-studio)

The full list of third-party licenses is in the app under Settings › About › Third-party licenses. If you or your project is missing here, please contact us.
