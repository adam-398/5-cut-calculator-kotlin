# Five Cut

![Five Cut: a perfectly square sled in five cuts](assets/feature-graphic.jpg)

Five Cut is a woodworking helper for squaring a crosscut sled with the five-cut method. Cut a test strip, enter four measurements, and the app tells you how far to move the fence, down to 0.05 mm.


[Get it on Google Play](https://play.google.com/store/apps/details?id=dev.auroralaboratories.fivecutmethod)

## Screenshots

<p>
  <img src="assets/screenshot-1-square-your-sled.jpg" alt="Fence adjustment result" width="250">
  <img src="assets/screenshot-2-know-when-square.jpg" alt="Square result, no adjustment needed" width="250">
  <img src="assets/screenshot-3-no-account.jpg" alt="No accounts, no ads, no internet" width="250">
</p>

## Features

- Five-cut method: enter the strip widths and lengths and get the exact fence adjustment
- Tells you which direction to move the fence, and when the sled is already square
- Pivot position setting (left or right of the blade)
- Built-in inch and mm unit converter, with fractions like 1 3/4
- No accounts, no ads, works fully offline

## Platforms

| Platform | Status |
|----------|--------|
| Android  | Released on Google Play |
| iOS      | In progress, not yet released |

## Tech stack

Five Cut is built with Kotlin Multiplatform and Compose Multiplatform. The UI and calculation logic are shared between Android and iOS.

- **UI:** Compose Multiplatform
- **Tests:** Kotlin unit tests for the calculation, parsing and formatting logic
- **CI:** GitHub Actions builds and tests every push

### Android

Requirements: Android Studio, JDK 17 or later.

```
./gradlew :androidApp:assembleDebug
```

Or open the project in Android Studio and run the `androidApp` configuration.

### iOS

Requirements: macOS, Xcode.

Open `iosApp/iosApp.xcodeproj` in Xcode and run on a device or simulator.

### Tests

```
./gradlew :shared:allTests
```
