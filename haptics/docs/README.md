# tigr_haptics documentation

- [Usage](usage.md): the four functions and the no-op `haptics` import.
- [Android backend](android.md): what `haptics.haptics_android` does, durations, and its current build limits.

## Platforms

| Import | State |
|---|---|
| `haptics` | Tests pass on Windows x64 and Linux x64. A program using it also builds for `android-arm64` and `android-armv7`, not run on a device. |
| `haptics.haptics_android` | Does not build for Android. See [Android backend](android.md). |

Other targets have not been verified.

## Origin

The API shape is modelled on [tauri-plugin-haptics](https://github.com/tauri-apps/tauri-plugin-haptics) (MIT or Apache-2.0). No upstream code is copied, so the upstream licence text is not reproduced. Upstream uses these platform APIs, none of which this module calls:

- iOS: `UIImpactFeedbackGenerator`, `UINotificationFeedbackGenerator`
- Android: `Vibrator` and `VibrationEffect` (API 26 and later), `HapticFeedbackConstants`

## Where the code is

The [module map](../MODULE_MAP.md) lists each file and its public names.
