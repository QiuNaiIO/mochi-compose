# Six-platform support

[Guides](../../README.md#guides)  /  [简体中文](../zh_CN/guide/platforms.md)

The same components and example pages run on Android, iOS, Windows, macOS, Linux and the web. Shared UI is maintained once; each platform entry only adds system interfaces and a rendering host instead of copying the pages.

## Platform matrix

| Platform | Entry | Technology | Build command | Host |
|---|---|---|---|---|
| Android | `example` and each library's `androidMain` | Jetpack Compose, AGSL / GLSL | `./gradlew :example:assembleDebug` | JDK 17+, Android SDK 36 |
| iOS | `native-apple/mochi-compose`, `example-ios` | Kotlin/Native, Compose iOS, Skia / SkSL | `./gradlew -Pmochi.apple :example-ios:compileKotlinIosArm64` | macOS with Xcode; code compilation also runs on supported Kotlin/Native hosts |
| Windows | JVM `desktop` target of `example-desktop` | Compose Desktop, Skiko Direct3D | `./gradlew :example-desktop:run` | Windows x64, JDK 21 |
| macOS | same | Compose Desktop, Skiko Metal | `./gradlew :example-desktop:run` | macOS, JDK 21 |
| Linux | same | Compose Desktop, Skiko OpenGL | `./gradlew :example-desktop:run` | Linux, JDK 21 |
| Web | `web/mochi-compose`, `example-web` | Kotlin/Wasm, Skia / SkSL | `./gradlew -Pmochi.web :example-web:wasmJsBrowserDistribution` | JDK 21, a browser |

Windows, macOS and Linux share one JVM `desktop` target; they do not need a separate Kotlin Target each. The renderer and installer format follow the current system:

| System | Renderer | `packageDistributionForCurrentOS` |
|---|---|---|
| Windows | Direct3D | MSI |
| macOS | Metal | DMG |
| Linux | OpenGL | AppImage, DEB |

Use `-Dskiko.renderApi=SOFTWARE` to force software rendering when diagnosing graphics-driver problems. The separate native Windows build is described in [Windows native build](windows-native.md) and is not the main Compose Desktop path.

## How the source is shared

| Source set / directory | Contents |
|---|---|
| Each library's `src/commonMain`, `example/src/commonMain` | Components, theme, graphics effects and example pages shared by all six platforms |
| `mochi-compose/src/androidMain`, `example/src/main` | Android system interfaces and example entry point |
| `mochi-compose/src/desktopMain`, `example-desktop/src/main` | JVM desktop system interfaces, window and example entry point |
| `native-apple/mochi-compose/src/iosMain`, `example-ios/src/iosMain` | iOS system interfaces and example entry point |
| `web/mochi-compose/src/wasmJsMain`, `example-web/src/wasmJsMain` | Browser system interfaces and example entry point |

The iOS and web wrappers use Gradle `Sync` tasks to compile the libraries' `commonMain` and the Skia-based drawing files from `desktopMain` into their own Target, then add the matching `iosMain` / `wasmJsMain` implementations. Native desktop and Android compile the original modules' Targets directly. Edit the original modules, never the generated copies under `build/generated` or `build/library`.

`mochi-compose`, `mochi-icons`, `mochi-nothing`, `mochi-ios`, `mochi-m3`, `mochi-nav-typed` and `mochi-markdown` are compiled into the iOS wrapper. The switches, checkboxes, sliders, text fields and wavy progress in `mochi-m3` are drawn by Mochi itself and do not need Google's `material3` library. `mochi-material3` is only for apps already using `MaterialTheme`, and `mochi-navigation3` stays on Android and desktop; see their own guides for the full bridge and Navigation 3 support.

## Graphics and platform differences

Component APIs stay the same across all six platforms; differences are limited to system capabilities:

- **Android**: AGSL on API 33+, GLSL and OpenGL ES 3 on API 29–32, with version-based system-blur fallbacks. Wallpaper color extraction, system bars, the in-app browser and haptics come from `androidMain`.
- **Desktop JVM**: Liquid Glass, G2, Metaball, Lens, shape morphing and spring animation use Skiko / SkSL. Native Windows snapping and window animations are enabled on Windows only; macOS and Linux use the library's own drag, resize and title-bar implementation. Wallpaper colors fall back to theme colors and the in-app browser renders nothing.
- **iOS**: color, typography, shapes, Liquid Glass, G2, refraction, Metaball, Lens, blur and animation use Compose iOS's Skia / SkSL path, not Android's AGSL or GLSL code. Wallpaper colors and the in-app browser are absent; links open in system Safari. When screen corner radii are unavailable, fixed radii are used. Actual liquid-glass appearance depends on the device GPU and OS version and needs checking on hardware.
- **Web (Kotlin/Wasm)**: also draws through Skia / SkSL; the first shader compilation in a browser can pause briefly. Canvas text cannot read system fonts, so the example's bundled fonts cover common Chinese characters. The in-app browser and web preview are absent. Scrolling, haptics and window behavior use browser capabilities and do not promise the same system-level feedback as a phone.

When an effect differs on a device, first check which drawing path it uses, then consult [Android support](compatibility.md), [Effects](effects.md), [Theme and materials](theme.md), [iOS native build](ios-native.md) and [Web version](web.md) for fallback details.

## Verification commands

Run the shared tests first, then build the entries this host supports:

```bash
# Shared components and desktop JVM tests
./gradlew :mochi-compose:desktopTest :mochi-icons:desktopTest :mochi-ios:desktopTest \
  :mochi-m3:desktopTest :mochi-material3:desktopTest :mochi-nav-typed:desktopTest :mochi-markdown:desktopTest

# Android
./gradlew :example:assembleDebug

# Desktop installer for the current system
./gradlew :example-desktop:packageDistributionForCurrentOS

# Web
./gradlew -Pmochi.web :example-web:wasmJsBrowserDistribution

# iOS target compilation (on a supported Kotlin/Native host)
./gradlew -Pmochi.apple :example-ios:compileKotlinIosArm64
```

See [iOS native build](ios-native.md) for generating the Xcode project, building and signing. See [Web version](web.md) for serving the web output locally. CI for Android, web and iOS lives in `.github/workflows/build.yml`, `web.yml` and `ios.yml`.

On hosts unsupported by Kotlin/Native (for example Linux ARM64), building with `-Pmochi.apple` skips the iOS modules with a warning while the other platforms still build. That means the test host does not fit iOS, not that the iOS Targets are unconfigured.
