# Memslide Privacy Policy

Effective date: December 30, 2026
Developer: Zilin Li
Contact email: 13033838066@163.com

Welcome to “Memslide” (hereinafter referred to as “the App”). We value your privacy. This policy explains how the App accesses, uses, and stores information relating to you. Please read it carefully before use. If you do not agree to this policy, please do not use the App.

## 1. Overview

The App is a photo organization tool that helps you browse, keep, or delete photos and videos. It provides cleanup features for similar photos, blurry photos, screenshots, and other content, as well as a footprint map, year reports, long-image creation, and Home Screen widgets.

The App does not have an account system, and the developer does not operate its own servers to store your photos or review records. The photos and videos themselves are not uploaded to servers of the developer or any third party.

Please note in particular: after you give your consent, “AI Analysis” on the Cleanup page sends aggregated statistics about your photo library to the third-party AI service DeepSeek to generate report text. See Section 3 for details.

## 2. Information Processed on Your Device

**Photo library.** After you grant permission, the App reads the photos and videos in your photo library, along with their attributes such as capture time, media type, and file size, to display, group, and organize them. You can choose to allow access to all photos or only to selected photos.

**Location information in photos.** If a photo itself records the location where it was taken, the App reads this location information and uses it for the footprint map, organizing by location, and location statistics in year reports. The App does not request location permission and does not obtain your current location. To convert the locations where photos were taken into city, province, and country names, the App uses Apple's system geocoding service (CLGeocoder). This process requires an internet connection, and Apple processes the data in accordance with its privacy policy. Map outlines are drawn using local map data bundled with the App; no online map service is used.

**On-device analysis.** All of the following analyses are performed on your device, and the analysis results are stored only on your device:

- Similar photos and duplicate photos: Apple's Vision framework is used to compare the visual features of images on your device.
- Blurry photos: The sharpness of images is used on your device to identify photos that may be blurry.
- Screenshot text recognition (“Find text in screenshots”): Apple's Vision framework is used to recognize text in screenshots on your device. The recognition results are stored only on your device and are used for keyword searches.
- Scene classification: For year reports and AI Analysis, Apple's Vision framework is used on your device to classify a sample of photos into scene categories such as People, Food, Pets & Animals, and Scenery, and to calculate the proportion of each category.

If some photos or videos are stored only in iCloud Photos and the full files are not on your device, the system may download them from your own iCloud Photos for display or analysis. This is Apple's iCloud Photos service.

**Review records.** Your review actions, such as keeping and deleting, your review progress, your saved stopping points, your preferences, your daily limits, your cached membership status, and the analysis results described above are stored in the App's storage space on your device.

**Saving to your photo library.** When you save year report images or long images you have created, the App requests “Add Photos Only” permission to write the generated images to your photo library.

**Deleting photos.** The App deletes photos only after you confirm. Deleted photos go to “Recently Deleted” in the system photo library and can be recovered in the Photos app during the system's retention period.

**Home Screen widgets.** The “Random Memories” widget reads your photo library on your device and displays photos at random. It does not upload photos.

## 3. AI Analysis and DeepSeek

The Cleanup page provides “AI Analysis”, which generates a cleanup report based on your photo library, including an overview of your library, key findings, cleanup suggestions, and a day-by-day plan.

**Your consent is required.** Before a report is generated for the first time, the App displays a dialog explaining what will be sent. Data is sent only after you tap “Agree and Create”. You can tap “Withdraw AI Consent” on the report page at any time. After you withdraw consent, you will be asked again before a report is generated.

**What is sent.** After you give your consent, the App sends statistics aggregated on your device to the third-party AI service DeepSeek (API endpoint: api.deepseek.com), and DeepSeek's models generate the report text. The statistics sent include:

- The total numbers of photos, videos, and Live Photos, the number of pending items, and the amount of space that can be freed;
- The number of items and the storage used by each type of content, as well as recent growth;
- The number of photos by year;
- The number of screenshots, the number of older screenshots, and estimated proportions of screenshot types;
- The number of groups and the number of items in burst or similar photos;
- Your review habits, such as the number of times you have kept or deleted items, the number of active days, and the proportion of each type of content deleted;
- The proportions of scenes derived from on-device scene classification;
- The number and size of groups that are candidates for cleanup.

**What is not sent.** Photos, videos, thumbnails, text recognized in screenshots, locations where photos were taken, album names, and photo identifiers are not sent to DeepSeek.

**Storage of reports.** Generated reports and the corresponding statistics are stored on your device.

**How DeepSeek processes the data.** These statistics are processed by DeepSeek in accordance with its terms of service and privacy policy. The developer does not control how DeepSeek processes data.

Apart from this feature, the App does not send your photos or review data to any third-party AI service.

## 4. iCloud Sync (a membership feature, and only after you turn it on)

Review progress is stored only on your device by default. Members can manually turn on “iCloud Sync” in Settings. Once it is turned on, the App syncs your review progress to your own private iCloud space, using Apple's iCloud and CloudKit services, and Apple processes the data in accordance with its privacy policy.

The synced content includes: on-device identifiers and iCloud Photos identifiers for photos, actions such as keeping or deleting and the times of those actions, review stopping points, and preferences such as photos per group and cooldown times. Album names are removed during syncing, and the synced content does not include photos, text recognized in screenshots, or locations where photos were taken.

You can turn off syncing at any time, or use “Clear iCloud records” to delete the review records in the cloud; records on your device are not affected. When your membership expires, syncing stops, and records on your device are retained.

## 5. In-App Purchases

Membership purchases and subscriptions are processed by Apple's App Store and StoreKit. We do not collect or store your payment information, such as payment card numbers or bank accounts. Apple may process purchase and subscription status in accordance with its privacy policy to complete transactions, restore purchases, and prevent fraud.

## 6. What We Do Not Do

- We do not upload your photos or videos to servers of the developer or any third party.
- We do not integrate any third-party advertising SDKs.
- We do not integrate any third-party analytics or crash reporting SDKs.
- We do not sell your personal information to advertisers or other developers.
- We do not request location permission and do not use notifications.

## 7. Permissions

The App may request the following system permissions:

- Photos (read and write): to browse, organize, and delete photos and videos, and to add photos to albums.
- Photos (add only): to save year report images and long images you have created to your photo library.

You can change or revoke photo access permission in system settings at any time. After it is turned off, features that depend on your photo library will be unavailable. Deleting the App does not delete photos in the system photo library.

## 8. Retention and Deletion of Information

Data stored on your device is removed along with the App when you uninstall the App.

If you have turned on iCloud Sync, your review progress may also remain in your iCloud account. You can clear the cloud records in the App or manage them in iCloud in system settings.

The retention and deletion of the statistics that you agreed to send to DeepSeek are governed by DeepSeek's policies.

## 9. Third-Party Services

The App uses system services provided by Apple, including the photo library and iCloud Photos, system geocoding, iCloud and CloudKit, and in-app purchases. These services are governed by Apple's privacy policy.

Apple Privacy Policy: https://www.apple.com/legal/privacy/

After you give your consent, “AI Analysis” uses DeepSeek's services. Please refer to DeepSeek's official website for its privacy policy.

## 10. Minors

If you are a minor, please use the App with the consent and under the guidance of your guardian.

## 11. Policy Updates

We may revise this policy from time to time and will update the effective date on this page. If a change has a material effect on your rights, we will notify you in a reasonable manner.

## 12. Contact Us

If you have any questions about this policy or the processing of personal information, please send an email to: 13033838066@163.com
