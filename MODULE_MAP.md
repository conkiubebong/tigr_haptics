# Module map

Distribution `tigr-haptics`; imports `haptics` (stub, all platforms) and `haptics_android` (Android 11+).

## Capabilities

| Task | Public API | Source |
| --- | --- | --- |
| Vibrate for a fixed duration | `haptic_vibrate(ms)` | `haptics.tg`, `haptics_android.tg` |
| Impact feedback (light / medium / heavy) | `haptic_impact(style)` | `haptics.tg`, `haptics_android.tg` |
| Notification feedback (success / warning / error) | `haptic_notification(type)` | `haptics.tg`, `haptics_android.tg` |
| Selection-changed tick | `haptic_selection()` | `haptics.tg`, `haptics_android.tg` |

`haptics` returns immediately on Windows and Linux (no-op stubs).  `haptics_android` spawns `cmd vibrator vibrate <ms>` on Android 11+ and depends on `tigr-process` for `proc_linux` / `proc_command`.

## Source ownership

- `haptics.tg`: no-op stubs; no dependencies; all platforms.
- `haptics_android.tg`: Android backend via `cmd vibrator vibrate`; depends on `proc_command` and `proc_linux`; android-arm64, android-armv7.
- `tests/test_haptics_stub.tg`: Windows x64 tests for the stub import.

## Public API

haptics.tg and haptics_android.tg (same signatures)

- `haptic_vibrate(ms: int) -> None` — vibrate for ms milliseconds; no-op / spawns cmd vibrator
- `haptic_impact(style: str = "medium") -> None` — style: "light" (20 ms), "medium" (50 ms), "heavy" (100 ms)
- `haptic_notification(type: str = "success") -> None` — type: "success" (50 ms), "warning" (80 ms), "error" (100 ms)
- `haptic_selection() -> None` — selection tick (10 ms)

## Dependencies

- `haptics.tg` → no imports
- `haptics_android.tg` → `proc_command` (tigr-process), `proc_linux` (tigr-process)
