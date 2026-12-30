# Memslide Open-source licenses

Effective date: December 30, 2026
Developer: Zilin Li
Contact email: 13033838066@163.com

This document lists the third-party components used by “Memslide” (hereinafter referred to as “the App”) and information about their licenses.

## 1. Third-Party Open-Source Libraries

After checking the project for the current version, the App does not include any third-party open-source libraries:

- It does not use Swift Package Manager dependencies, and the project has no Package.resolved file.
- It does not use CocoaPods or any other third-party dependency management tool.
- It does not link any third-party frameworks or static libraries.
- It does not include any third-party font files; the interface uses system fonts.

Therefore, there are currently no third-party open-source license texts that need to be included with the App. If third-party open-source libraries are introduced in the future, we will add their names, versions, and licenses to this page.

## 2. Apple System Frameworks

The App uses system frameworks provided by Apple, including SwiftUI, UIKit, Foundation, Photos, PhotosUI, Vision, AVFoundation, AVKit, CoreLocation, CoreGraphics, ImageIO, CryptoKit, StoreKit, CloudKit, SwiftData, WidgetKit, and others. These frameworks are part of iOS and are provided under the Apple Developer Program License Agreement. They are not third-party open-source components.

Among them, Vision is used on your device for similar photo comparison, screenshot text recognition, and scene classification.

## 3. Third-Party Online Services

After you give your consent, “AI Analysis” on the Cleanup page calls DeepSeek's API over the network to generate report text. This is an online service, not a software component distributed with the App, and therefore open-source licenses do not apply to it. For information on how the related data is processed, see the Memslide Privacy Policy.

## 4. Map Data and Image Assets in the App

The App includes outline and coordinate data used to draw the footprint map and the year report map, as well as sample images used on the onboarding pages. These files do not come with any third-party license or source information in the project. They are not open-source code libraries. If they contain materials from third parties, attribution should be added in accordance with the license requirements of their sources.

## 5. Contact Us

If you have any questions about this document, please send an email to: 13033838066@163.com
