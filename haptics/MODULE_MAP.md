# Module map

Distribution `tigr_haptics`; import `haptics` (no-op stubs) and its submodule `haptics.haptics_android` (Android backend, does not build for Android yet, see [docs/android.md](docs/android.md)).

## Capabilities

| Task | Public API | Source |
| --- | --- | --- |
| Vibrate for a fixed duration | `haptic_vibrate(ms)` | `__init__.tg`, `haptics_android.tg` |
| Impact feedback (light / medium / heavy) | `haptic_impact(style)` | `__init__.tg`, `haptics_android.tg` |
| Notification feedback (success / warning / error) | `haptic_notification(type)` | `__init__.tg`, `haptics_android.tg` |
| Selection-changed tick | `haptic_selection()` | `__init__.tg`, `haptics_android.tg` |

`haptics` returns immediately (no-op stubs).  `haptics.haptics_android` spawns `cmd vibrator vibrate <ms>` and depends on `tigr_process` for `proc_linux` / `proc_command`.

## Source ownership

- `__init__.tg`: no-op stubs; no dependencies.
- `haptics_android.tg`: Android backend via `cmd vibrator vibrate`; depends on `proc_command` and `proc_linux`.
- `tests/test_haptics_stub.tg`: tests for the stub import (Windows x64, Linux x64).

## Public API

`__init__.tg` and `haptics_android.tg` (same signatures)

- `haptic_vibrate(ms: int) -> None` — vibrate for ms milliseconds; no-op / spawns cmd vibrator
- `haptic_impact(style: str = "medium") -> None` — style: "light" (20 ms), "medium" (50 ms), "heavy" (100 ms)
- `haptic_notification(type: str = "success") -> None` — type: "success" (50 ms), "warning" (80 ms), "error" (100 ms)
- `haptic_selection() -> None` — selection tick (10 ms)

## Dependencies

- `__init__.tg` → no imports
- `haptics_android.tg` → `proc_command` (tigr_process), `proc_linux` (tigr_process)
