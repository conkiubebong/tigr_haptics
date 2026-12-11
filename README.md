# tigr-haptics

Haptic feedback for Android and iOS: vibrate, impact, notification and selection.

On **Android 11+** the module calls `cmd vibrator vibrate <ms>` via a shell spawn.  On **Windows and Linux** every function is a no-op so callers can use a single code path in cross-platform projects and add the Android backend without conditional logic.

API modelled on [tauri-plugin-haptics](https://github.com/tauri-apps/tauri-plugin-haptics) (MIT/Apache-2.0).  No code is copied.

## Install

```sh
daomai install tigr-haptics
```

## Import

### All platforms (no-op stubs)

```python
import haptics

haptics.haptic_vibrate(100)
haptics.haptic_impact("medium")
haptics.haptic_notification("success")
haptics.haptic_selection()
```

### Android (real vibration)

```python
import haptics_android

haptics_android.haptic_vibrate(100)
haptics_android.haptic_impact("medium")
haptics_android.haptic_notification("success")
haptics_android.haptic_selection()
```

## API

Both `haptics` and `haptics_android` expose the same four functions:

| Function | Description |
| --- | --- |
| `haptic_vibrate(ms: int)` | Vibrate for `ms` milliseconds. Values ≤ 0 are ignored. |
| `haptic_impact(style: str = "medium")` | Impact feedback: `"light"` (20 ms), `"medium"` (50 ms), `"heavy"` (100 ms). |
| `haptic_notification(type: str = "success")` | Notification pattern: `"success"` (50 ms), `"warning"` (80 ms), `"error"` (100 ms). |
| `haptic_selection()` | Selection-changed tick (10 ms). |

## Android backend

`haptics_android` requires `tigr-process` (for `proc_linux` and `proc_command`) and targets android-arm64 and android-armv7.  It runs:

```
cmd vibrator vibrate <ms>
```

The call times out after 2 seconds and failures are silently ignored, so a missing vibrator service does not crash the application.

## Origin

API shape modelled on tauri-plugin-haptics (MIT/Apache-2.0):
- iOS: `UIImpactFeedbackGenerator`, `UINotificationFeedbackGenerator`
- Android: `Vibrator` / `VibrationEffect` (API 26+), `HapticFeedbackConstants`

No upstream code is copied.  The upstream license text is not required because nothing is reproduced.
