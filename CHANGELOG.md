# What's new

Updates to Easy Isometric for iPad and iPhone, plus changes to the website. App Store releases, internal previews, and work in development have separate availability labels.

## 0.27.1 — TestFlight preview

> **Available to invited TestFlight testers.** Build 174. December 8, 2026. Requires iOS or iPadOS 15 or later. An App Store release has not been confirmed.

- Apple has confirmed that this build completed processing and is available for TestFlight testing. App Review and public distribution status remain unverified.
- See the work under test below for recent tee-placement changes. The exact contents of build 174 have not been independently verified.

## 0.27

> **Released on the App Store.** November 24, 2026 (US listing). Requires iOS or iPadOS 15 or later.

### Improvements

- Preview and rotate the branch of a standard or reducing tee before placing it. Cancel leaves the drawing unchanged.

### Fixes

- If you tap Sync while offline, the app asks you to reconnect so you can sync your drawings.

## 0.26.2

> **Released on the App Store.** November 19, 2026. Requires iOS 15 or later.

### Fixes

- Fixed additional crashes that could occur when switching drawings during PDF export or when the app encountered invalid drawing data.
- If the app cannot prepare a PDF, it shows an error and lets you try again.

## 0.26.1

> **Released on the App Store.** November 19, 2026 (US listing). Requires iOS 15 or later.

### Fixes

- Fixed a crash when sharing drawings as PDFs if a pipe is connected to a flange. The fix also covers drawings with a blind flange attached.

## 0.26

> **Released on the App Store.** November 9, 2026 (US listing). Requires iOS 15 or later.

### Improvements

- Drawing saves show Saving, Saved, or Save failed. Retry a failed save or recover the last valid copy of a drawing.
- Sync checks that each project contains all its sheets before upload. Incomplete projects cannot replace a complete cloud copy.
- PDF export offers Letter, A4, and Tabloid paper sizes. Dense drawings use numbered detail pages and compact labels. Bill of materials pages use the selected paper size.
- Subscription purchases first check unfinished Apple transactions. This helps a new purchase proceed after an expired renewal.

### Fixes

- Compact PDF exports retain arrowheads on branch attachment dimensions. Very short dimensions keep their existing hidden-arrow behavior.
- Sync & Log Out keeps you signed in and retains local drawings when sync fails. You can retry after the connection recovers.

## Website refresh

> **Available now.** October 22, 2026. No app update is required.

- Refreshed the website while keeping existing tutorial and policy links available.
- Kept the drawing tutorials and product information together on the home page.
- Updated the contact form and clarified the 48-hour app trial and Apple's separate introductory subscription offer.

## 0.25

> **Released on the App Store.** October 22, 2026. Requires iOS 15 or later.

### Improvements

- Improved subscription purchases and Restore Purchases, including recovery of eligible older purchases.
- Improved sign-in recovery and access after an offline launch.
- Improved saved drawing handling when updating the app.
- Added an account deletion request in Profile.
- Clarified trial access and subscription messages.

### Fixes

- Fixed pipe length editing at whole-foot values.
- Corrected nominal pipe size labels in the bill of materials and PDF output while preserving metric settings.

## In development

> **Tee placement under test.** Implemented and tested in the iOS source. Availability in the App Store app has not been confirmed.

- Connect a standard or reducing tee by its branch to a compatible pipe end or fitting. Keep the branch aligned while rotating the straight run.
- Retain the branch connection and straight-run orientation after saving and reopening a drawing.
- Dropping a tee just inside a pipe's open end now offers the end-connection preview when the drop is within snap range.

> **Under test.** These sync changes are not enabled in the customer app. No public release date is set.

- Keep separate copies when two devices change the same drawing.
- Retain pending edits through connection failures, app restarts, and account switching.
- Add drawing history, Trash, and Restore controls for sync recovery.

[Get Easy Isometric](https://apps.apple.com/us/app/easy-isometric-pipe-iso-app/id1463534058) or [contact support](https://www.easyisometric.com/#contact).
