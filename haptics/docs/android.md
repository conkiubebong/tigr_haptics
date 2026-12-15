# Android backend

`haptics.haptics_android` has the same four functions as [`haptics`](usage.md). Import it by its full name, for example `from haptics.haptics_android import haptic_impact`. A bare `import haptics_android` is not found.

## Current state

**It does not build for `android-arm64` or `android-armv7`.** It runs the command through `proc_linux` from `tigr_process`, which calls `libc.so.6` through `tigr_posix`. With DaoMai 0.2.7 both Android builds stop with an error that Android needs `libc.so`.

A program that imports it does build for `linux-x64`, but that is not useful for vibration: it needs the Android `cmd vibrator` service. It has never been verified on an Android device.

## What the code does

Each call starts this program, with a 2000 ms timeout:

```
cmd vibrator vibrate <ms>
```

The result is discarded, so a failure is not reported to the caller. The call returns after `cmd` exits or the timeout ends it. The source states that `cmd vibrator vibrate` needs Android 11 (API 30) or later.

| Call | Duration |
|---|---|
| `haptic_vibrate(ms)` | `ms`; nothing is run when `ms` is 0 or less |
| `haptic_impact("light")` | 20 ms |
| `haptic_impact("medium")` (default) | 50 ms |
| `haptic_impact("heavy")` | 100 ms |
| `haptic_notification("success")` (default) | 50 ms |
| `haptic_notification("warning")` | 80 ms |
| `haptic_notification("error")` | 100 ms |
| `haptic_selection()` | 10 ms |

An unknown impact style counts as `"medium"`, and an unknown notification type as `"success"`. Each notification is a single vibration.

## Dependencies

- [`tigr_process`](https://github.com/conkiubebong/tigr_process): `proc_command`, `proc_linux`
- [`tigr_posix`](https://github.com/conkiubebong/tigr_posix): needed by `proc_linux`

This module's `update.json` does not declare them, so install them yourself.
