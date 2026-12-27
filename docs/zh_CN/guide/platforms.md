# 六平台支持

[指南](../../../README.zh-CN.md#指南)  /  [English](../../guide/platforms.md)

同一套组件和示例页面可以运行在 Android、iOS、Windows、macOS、Linux 与网页。公共界面只维护一份，各平台入口只补系统接口和渲染宿主，不复制一份页面代码。

## 平台矩阵

| 平台 | 入口 | 技术 | 构建命令 | 主机 |
|---|---|---|---|---|
| Android | `example`、`mochi-compose` 等库的 `androidMain` | Jetpack Compose，AGSL / GLSL | `./gradlew :example:assembleDebug` | JDK 17+、Android SDK 36 |
| iOS | `native-apple/mochi-compose`、`example-ios` | Kotlin/Native、Compose iOS、Skia / SkSL | `./gradlew -Pmochi.apple :example-ios:compileKotlinIosArm64` | macOS 与 Xcode；仅编译代码可在受支持的 Kotlin/Native 主机上完成 |
| Windows | `example-desktop` 的 JVM `desktop` 目标 | Compose Desktop、Skiko Direct3D | `./gradlew :example-desktop:run` | Windows x64、JDK 21 |
| macOS | 同上 | Compose Desktop、Skiko Metal | `./gradlew :example-desktop:run` | macOS、JDK 21 |
| Linux | 同上 | Compose Desktop、Skiko OpenGL | `./gradlew :example-desktop:run` | Linux、JDK 21 |
| Web | `web/mochi-compose`、`example-web` | Kotlin/Wasm、Skia / SkSL | `./gradlew -Pmochi.web :example-web:wasmJsBrowserDistribution` | JDK 21、浏览器 |

Windows、macOS 与 Linux 共用同一个 JVM `desktop` 目标，不需要各自声明一个 Kotlin Target。渲染后端和安装包格式按当前系统选择：

| 系统 | 渲染后端 | `packageDistributionForCurrentOS` |
|---|---|---|
| Windows | Direct3D | MSI |
| macOS | Metal | DMG |
| Linux | OpenGL | AppImage、DEB |

可以用 `-Dskiko.renderApi=SOFTWARE` 强制使用软件渲染，排查显卡驱动导致的问题。单独的原生 Windows 构建见 [Windows 原生版](windows-native.md)，它不属于 Compose Desktop 主路径。

## 源码怎么复用

| 源集 / 目录 | 内容 |
|---|---|
| 各库 `src/commonMain`、`example/src/commonMain` | 组件、主题、图形效果和示例页面，六平台共用 |
| `mochi-compose/src/androidMain`、`example/src/main` | Android 系统接口和示例入口 |
| `mochi-compose/src/desktopMain`、`example-desktop/src/main` | JVM 桌面系统接口、窗口和示例入口 |
| `native-apple/mochi-compose/src/iosMain`、`example-ios/src/iosMain` | iOS 系统接口与示例入口 |
| `web/mochi-compose/src/wasmJsMain`、`example-web/src/wasmJsMain` | 浏览器系统接口与示例入口 |

iOS 与网页包装层通过 Gradle `Sync` 任务，把库模块的 `commonMain` 和 `desktopMain` 中依赖 Skia 的绘制代码编进自己的 Target，再补上各自的 `iosMain` / `wasmJsMain` 实现。原生桌面与 Android 则直接编译原模块的多个 Target。因此修改组件时只改原模块，不要改 `build/generated`、`build/library` 下的同步副本。

`mochi-compose`、`mochi-icons`、`mochi-nothing`、`mochi-ios`、`mochi-m3`、`mochi-nav-typed` 与 `mochi-markdown` 进入 iOS 包装层。`mochi-m3` 的开关、勾选框、滑块、输入框与波浪进度都由 Mochi 自己绘制，不需要 Google 的 `material3` 库。`mochi-material3` 只用于已经使用 `MaterialTheme` 的应用，`mochi-navigation3` 仍留在 Android 与桌面端；它们的完整桥接与 Navigation 3 支持见各自文档。

## 图形与平台差异

同一批组件 API 在六个平台保持不变，差异集中在系统能力：

- **Android**：API 33+ 使用 AGSL，API 29–32 使用 GLSL 与 OpenGL ES 3，系统模糊按版本降级。壁纸动态取色、系统栏、内置浏览器和触觉反馈由 `androidMain` 提供。
- **桌面 JVM**：Liquid Glass、G2、Metaball、Lens、形状变形与弹簧动画走 Skiko / SkSL。原生 Windows 窗口贴靠与动画只在 Windows 上启用；macOS 和 Linux 使用库内的拖动、调整大小与标题栏实现。壁纸取色退回主题自带配色，内置浏览器显示为空。
- **iOS**：颜色、排版、形状、Liquid Glass、G2、Refraction、Metaball、Lens、模糊与动画使用 Compose iOS 的 Skia / SkSL 路径，不执行 Android 的 AGSL 或 GLSL 代码。没有壁纸取色与内置浏览器，链接交给系统 Safari；屏幕圆角取不到时用固定圆角。液态玻璃的实际观感受设备 GPU 和系统版本影响，按设备检查。
- **Web（Kotlin/Wasm）**：同样使用 Skia / SkSL 绘制，浏览器首次编译着色器时可能有短暂停顿。画布不能读取系统字体，示例随包字体覆盖常用中文；内置浏览器和网页预览不提供。网页使用浏览器自身的滚动、触觉和窗口能力，不承诺与手机相同的系统级反馈。

某个效果在设备上表现不同时，先确认它使用的是哪条绘制路径，再对照 [Android 版本支持](compatibility.md)、[通用效果](effects.md)、[主题与材质](theme.md)、[iOS 原生版](ios-native.md)和[网页版](web.md)中的降级说明。

## 验证命令

在当前主机上先跑共享测试，再构建当前系统能承载的入口：

```bash
# 共享组件与桌面 JVM 测试
./gradlew :mochi-compose:desktopTest :mochi-icons:desktopTest :mochi-ios:desktopTest \
  :mochi-m3:desktopTest :mochi-material3:desktopTest :mochi-nav-typed:desktopTest :mochi-markdown:desktopTest

# Android
./gradlew :example:assembleDebug

# 桌面（当前系统的安装包）
./gradlew :example-desktop:packageDistributionForCurrentOS

# 网页
./gradlew -Pmochi.web :example-web:wasmJsBrowserDistribution

# iOS 的目标编译（在支持的 Kotlin/Native 主机上）
./gradlew -Pmochi.apple :example-ios:compileKotlinIosArm64
```

iOS 应用工程的生成、Xcode 构建和签名见 [iOS 原生版](ios-native.md)。网页产物的本地服务见 [网页版](web.md)。Android、网页与 iOS 的 CI 分别在 `.github/workflows/build.yml`、`web.yml` 与 `ios.yml`。

如果当前机器不受 Kotlin/Native 支持（例如 Linux ARM64），带 `-Pmochi.apple` 的构建会跳过 iOS 模块并给出警告，其他平台仍可正常构建。这表示测试主机不适配 iOS，不代表 iOS Target 未配置。
