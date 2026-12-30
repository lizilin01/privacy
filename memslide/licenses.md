# Memslide 开源许可说明

生效日期：2026 年 12 月 30 日
开发者：李子麟
联系邮箱：13033838066@163.com

本说明列出「Memslide」（以下简称「本应用」）使用的第三方组件及其许可情况。

## 1. 第三方开源库

经核对当前版本的工程，本应用没有引入第三方开源库：

- 没有使用 Swift Package Manager 依赖，工程中没有 Package.resolved。
- 没有使用 CocoaPods 或其他第三方依赖管理工具。
- 没有链接第三方框架或静态库。
- 没有附带第三方字体文件，界面使用系统字体。

因此，本应用目前没有需要随附的第三方开源许可证文本。如果以后引入第三方开源库，我们会在本页补充相应的名称、版本和许可证。

## 2. Apple 系统框架

本应用使用 Apple 提供的系统框架，包括 SwiftUI、UIKit、Foundation、Photos、PhotosUI、Vision、AVFoundation、AVKit、CoreLocation、CoreGraphics、ImageIO、CryptoKit、StoreKit、CloudKit、SwiftData、WidgetKit 等。这些框架是 iOS 系统的一部分，按 Apple 开发者计划许可协议提供，不属于第三方开源组件。

其中，Vision 用于本机的相似照片比对、截图文字识别和场景分类。

## 3. 应用内的地图数据与图片素材

本应用附带用于绘制足迹地图和年度报告地图的轮廓与坐标数据，以及引导页使用的示例图片。这些文件在工程中没有附带第三方许可或来源说明。它们不是开源代码库。如果其中包含来自第三方的素材，应按其来源的许可要求补充署名。

## 4. 联系我们

如对本说明有任何问题，请发送邮件至：13033838066@163.com
