# 运行示例

[指南](../../../README.zh-CN.md#指南)  /  [English](../../guide/running-examples.md)

示例应用里有每个组件的演示。只想看效果，可以从[最新的 GitHub Release](https://github.com/feice11/mochi-compose/releases/latest) 下载 APK 或 Windows 版，或直接打开[在线网页版](https://feice11.github.io/mochi-compose/)。下面讲怎样从源码运行六平台入口。

| 平台 | 需要 | 命令 |
|---|---|---|
| Android | JDK 17 或更高、Android SDK 36 | `./gradlew :example:installDebug` |
| iOS | 见 [iOS 原生版](ios-native.md) | 用 Xcode 运行 |
| Windows | JDK 21 | `./gradlew :example-desktop:run` |
| macOS | JDK 21 | `./gradlew :example-desktop:run` |
| Linux | JDK 21 | `./gradlew :example-desktop:run` |
| Windows 原生 | 见 [Windows 原生版](windows-native.md) | `./gradlew :example-native:packageNativeZip` |
| 网页（Alpha） | 见 [网页版](web.md) | `./gradlew -Pmochi.web :example-web:wasmJsBrowserDistribution` |

源码复用、渲染后端与各平台的能力边界见[六平台支持](platforms.md)。

## Android

先连接手机或启动模拟器，再从仓库根目录运行。

```bash
./gradlew :example:installDebug
```

只想确认代码能编译时，运行 `./gradlew :example:compileDebugKotlin`，不需要设备。

调试版和正式版签名不同，不能互相覆盖安装。手机上已经装了正式版时，先卸载再装。

## Windows

Windows、macOS 与 Linux 共用下面这份桌面示例。

desktop 目标处于 Alpha 阶段，适合预览组件和调试，不建议用于正式产品。

```bash
./gradlew :example-desktop:run
```

窗口默认 420 × 840 dp，不超过桌面工作区，最小可缩至 320 × 400 dp。拖动标题栏移动窗口，双击可最大化或还原。目录支持鼠标滚轮滚动，也可以按 Tab 切换条目，按 Enter 打开。

渲染后端按系统选择：Windows 使用 Direct3D，macOS 使用 Metal，Linux 使用 OpenGL。需要排查显卡驱动时可用 `-Dskiko.renderApi=SOFTWARE` 启动软件渲染。Windows 原生贴靠和窗口动画只在 Windows 启用；macOS 与 Linux 使用 Mochi 自己的拖动、调整大小和标题栏实现。

桌面端与 Android 有两处不同：壁纸取色使用默认配色，浏览器示例不带内嵌网页。

### 打包

```bash
./gradlew :example-desktop:packageDistributionForCurrentOS
```

当前系统对应的安装包格式是 Windows MSI、macOS DMG、Linux AppImage 与 DEB。产物在 `example-desktop/build/compose/binaries/main/` 下；免安装目录也保留完整运行时，可整体复制。

### 改代码时热重载

保存后窗口会自动更新，不用重新启动。

```powershell
./gradlew :example-desktop:hotRunDesktop -Pmochi.startPage=NavigationRail -Pmochi.windowSize=960x700
```

- `mochi.startPage` 直接打开某一页，可以写页面名、路由或界面标题，比如 `NavigationRail`、`wide-screen`、`theme/Colors`、`常驻侧栏`。
- `mochi.windowSize` 指定窗口初始大小。
- `@Composable` 函数体、默认值和主题数值可以热更新，页面状态不丢。改了 Gradle 配置、`Main.kt` 的启动代码、枚举项或打包资源后要重新启动。

多个工作区共用一把构建锁时，改用下面两条命令。第一条打开窗口后 Gradle 立即退出，每次改完代码运行第二条。

```powershell
./gradlew :example-desktop:hotRunDesktopAsync -Pmochi.hotAutoReload=false -Pmochi.startPage=NavigationRail
./gradlew :example-desktop:reload
```

## 源码在哪

| 目录 | 内容 |
|---|---|
| `example/src/commonMain/kotlin` | 各平台共用的页面 |
| `example/src/main/java` | Android 入口和平台实现 |
| `example-desktop/src/main/kotlin` | 桌面入口和平台实现 |
| `example-native/` | Windows 原生入口和自检 |
| `example-ios/` | iOS 入口、平台实现和 Xcode 工程 |
| `example-web/src/wasmJsMain` | 网页入口和浏览器实现 |

示例是组件目录，不是页面模板。新建应用请复制 [MochiAppStarter.kt](../../../example/src/main/java/ui/feice/mochi/starter/MochiAppStarter.kt)。桌面应用的窗口接入见[桌面窗口](../components/desktop-window.md)。
