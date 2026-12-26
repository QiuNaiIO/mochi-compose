# Run the example app

[Guides](../../README.md#guides)  /  [简体中文](../zh_CN/guide/running-examples.md)

The example app demonstrates every component. To just look around, download the APK or Windows build from the [latest GitHub release](https://github.com/feice11/mochi-compose/releases/latest), or open the [live web demo](https://feice11.github.io/mochi-compose/?lang=en). This page covers running all six entries from source.

| Platform | Requires | Command |
|---|---|---|
| Android | JDK 17 or later, Android SDK 36 | `./gradlew :example:installDebug` |
| iOS | See [iOS native build](ios-native.md) | Run from Xcode |
| Windows | JDK 21 | `./gradlew :example-desktop:run` |
| macOS | JDK 21 | `./gradlew :example-desktop:run` |
| Linux | JDK 21 | `./gradlew :example-desktop:run` |
| Windows native | See [Windows native build](windows-native.md) | `./gradlew :example-native:packageNativeZip` |
| Web (Alpha) | See [Web version](web.md) | `./gradlew -Pmochi.web :example-web:wasmJsBrowserDistribution` |

See [six-platform support](platforms.md) for source sharing, renderers and platform capability boundaries.

## Android

Connect a phone or start an emulator, then run this from the repository root.

```bash
./gradlew :example:installDebug
```

To check that the code compiles, run `./gradlew :example:compileDebugKotlin`. It needs no device.

A debug build cannot install over the release APK because their signatures differ. Uninstall the release first.

## Windows

Windows, macOS and Linux share the desktop example below.

The desktop target is in Alpha. Use it to preview and debug components, not in production apps.

```bash
./gradlew :example-desktop:run
```

The window opens at up to 420 × 840 dp and fits the desktop work area. Its minimum size is 320 × 400 dp. Drag the title bar to move the window, or double-click it to maximize and restore. Scroll the catalog with the mouse wheel, or press Tab to move between entries and Enter to open one.

The renderer follows the system: Direct3D on Windows, Metal on macOS and OpenGL on Linux. Pass `-Dskiko.renderApi=SOFTWARE` to force software rendering when diagnosing graphics drivers. Native snapping and window animations are enabled on Windows only; macOS and Linux use Mochi's own drag, resize and title-bar implementation.

Two things differ from Android: wallpaper colors use the default palette, and the browser demo has no embedded web page.

### Package

```bash
./gradlew :example-desktop:packageDistributionForCurrentOS
```

The formats are Windows MSI, macOS DMG, and Linux AppImage and DEB. Outputs are under `example-desktop/build/compose/binaries/main/`; the app directory with its bundled runtime is kept as well and can be copied as a whole.

### Hot reload

The window updates when you save, with no restart.

```powershell
./gradlew :example-desktop:hotRunDesktop -Pmochi.startPage=NavigationRail -Pmochi.windowSize=960x700
```

- `mochi.startPage` opens one page directly. Use a page name, route or title, such as `NavigationRail`, `wide-screen` or `theme/Colors`.
- `mochi.windowSize` sets the initial window size.
- `@Composable` bodies, defaults and theme values reload and keep the page state. Restart after changing Gradle files, startup code in `Main.kt`, enum entries or bundled assets.

When several worktrees share one build lock, use these commands instead. Gradle exits as soon as the first one opens the window. Run the second after each edit.

```powershell
./gradlew :example-desktop:hotRunDesktopAsync -Pmochi.hotAutoReload=false -Pmochi.startPage=NavigationRail
./gradlew :example-desktop:reload
```

## Where the source lives

| Directory | Contents |
|---|---|
| `example/src/commonMain/kotlin` | Pages shared by every platform |
| `example/src/main/java` | Android entry point and platform code |
| `example-desktop/src/main/kotlin` | Desktop entry point and platform code |
| `example-native/` | Native Windows entry point and self-checks |
| `example-ios/` | iOS entry point, platform code and Xcode project |
| `example-web/src/wasmJsMain` | Web entry point and browser code |

The example is a component catalog, not a page template. To start an app, copy [MochiAppStarter.kt](../../example/src/main/java/ui/feice/mochi/starter/MochiAppStarter.kt). For window setup in your own desktop app, see [Desktop window](../components/desktop-window.md).
