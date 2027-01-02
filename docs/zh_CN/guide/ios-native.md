# iOS 原生版

[指南](../../../README.zh-CN.md#指南)  /  [English](../../guide/ios-native.md)

iOS 原生版用 Kotlin/Native 编译 Mochi 和示例目录，在 iPhone 和 iPad 上直接运行。目前处于 Alpha 阶段，还没有发布到 Maven Central，接口随时可能变更。

想在 Android 或桌面端使用 iOS 风格的外观，看 [iOS 主题](ios-theme.md)。

## 安装示例

GitHub Actions 的 [iOS 构建](https://github.com/feice11/mochi-compose/actions/workflows/ios.yml)会生成未签名的安装包。

1. 打开最近一次成功的构建，下载 `mochi-ios-unsigned`，解压得到 `Mochi.ipa`。下载需要登录 GitHub。
2. 用自己的证书或签名工具签名，再安装到设备。

需要 iOS 15 或更高版本。

## 从源码构建

编译代码不需要 Mac，在 Windows 上也能运行，适合改代码时检查错误。

```bash
./gradlew :example-ios:compileKotlinIosArm64 -Pmochi.apple
```

Kotlin/Native 要求 macOS、Windows x64 或 Linux x64 主机。Linux ARM64 等不受支持的主机加了 `-Pmochi.apple` 时会跳过 iOS 模块并给出警告，其他平台仍可构建；Swift 启动代码和 Xcode 工程另需 Mac。

生成应用需要 Mac、Xcode 26、JDK 21 和 [XcodeGen](https://github.com/yonaskolb/XcodeGen)。

```bash
./gradlew :example-ios:syncAppResources -Pmochi.apple
cd example-ios/app
xcodegen
open Mochi.xcodeproj
```

在 Xcode 里选好签名团队和设备后运行。加启动参数 `-start_route slider` 可以直接打开某一页。

不加 `-Pmochi.apple` 时，Gradle 不会加载 iOS 模块。

## 接入到自己的界面

用 `MochiViewController` 作为应用的根页面，状态栏文字的深浅会跟随主题。

```kotlin
fun MainViewController(): UIViewController = MochiViewController {
    MochiTheme {
        App()
    }
}
```

组件库的图标和字体放在应用包的 `mochi-resources` 文件夹里，构建任务见 `example-ios/build.gradle.kts` 的 `syncAppResources`。`Info.plist` 必须把 `CADisableMinimumFrameDurationOnPhone` 设为 `true`，否则应用会在启动时退出。

## 源码结构

| 路径 | 内容 |
| --- | --- |
| `native-apple/mochi-compose` | 编译 Mochi 公共源码，补上 iOS 实现 |
| `example-ios/src` | 示例的 iOS 入口与系统功能，页面取自 `example` |
| `example-ios/app` | Xcode 工程的配置与启动代码 |
| `example-ios/scripts/sweep.sh` | 在模拟器里打开每个页面并截图 |

公共页面和组件在原模块里修改。`build/` 下的文件每次同步都会重新生成。

## 与 Android 的差别

- 没有壁纸取色，使用主题自带的配色。
- 没有内置浏览器，`MochiBrowserSheet` 和 `MochiWebPreviewCard` 不显示内容，链接在 Safari 中打开。
- 文字选择菜单使用系统样式。
- 读不到屏幕圆角的大小，侧推页使用固定圆角。
- 不包含 `mochi-material3` 主题桥接；`mochi-m3` 的 M3 控件（开关、勾选框、滑块、输入框与波浪进度）、`mochi-markdown` 与 `mochi-navigation3` 参与编译，示例里的 M3 控件页可用。
- `mochi-markdown` 已编入 iOS 版，Markdown 示例页可用。
