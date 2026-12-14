# Usage

`haptics` has four functions. In this import all of them return immediately without doing anything, whatever the target, including Android.

| Function | Meaning |
|---|---|
| `haptic_vibrate(ms: int)` | vibrate for `ms` milliseconds |
| `haptic_impact(style: str = "medium")` | impact feedback: `"light"`, `"medium"` or `"heavy"` |
| `haptic_notification(type: str = "success")` | notification feedback: `"success"`, `"warning"` or `"error"` |
| `haptic_selection()` | selection-changed tick |

No argument is checked: negative durations and unknown names are accepted and ignored. The import needs no other module.

```tigr
import haptics

def main() -> None:
    haptics.haptic_vibrate(100)
    haptics.haptic_impact("heavy")
    haptics.haptic_notification("error")
    haptics.haptic_selection()
    print("done")

main()
```

The durations each name maps to apply to the [Android backend](android.md), which has the same function signatures.
