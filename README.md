# Morphing Slider for Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/MorphingSlider?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A slider whose round thumb stretches into a tall pill while you drag it, with optional tick marks and snapping.

<img src="docs/preview.webp" width="400" alt="Slider thumb stretching while it is dragged">

## How it works

- `animateDpAsState` with a bouncy spring changes the height of the thumb.
- `Canvas` draws the track, the active part and the ticks.
- `snapValue` rounds the value to the nearest tick when snapping is on.

## Usage

```kotlin
var value by remember { mutableFloatStateOf(5f) }

MorphingSlider(
    value = value,
    onValueChange = { value = it },
    valueRange = 0f..10f,
    snapToTicks = true,
    tickCount = 5,
)
```

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/customslider/MainActivity.kt).

## License

[Apache License 2.0](LICENSE)
