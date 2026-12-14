# tigr-haptics

Haptic feedback calls for Tigr: vibrate, impact, notification and selection.

`import haptics` gives no-op functions that do nothing on any target, so a program can call them unconditionally. An Android backend that runs `cmd vibrator vibrate` is in the source, but **it does not build for Android targets yet** (see [Android backend](haptics/docs/android.md)). There is no iOS backend. The tests pass on Windows x64 and Linux x64.

## Install

```sh
daomai install tigr-haptics
```

## Quick start

```tigr
from haptics import haptic_impact

def main() -> None:
    haptic_impact("medium")    # returns at once, no vibration
    print("done")

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `haptics` | the four functions as no-ops | [Usage](haptics/docs/usage.md) |
| `haptics.haptics_android` | the same four functions through `cmd vibrator` | [Android backend](haptics/docs/android.md) |

Full index: [haptics/docs/README.md](haptics/docs/README.md). Licence: MIT or Apache-2.0.
