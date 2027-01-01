# OceanFit-Data

Workout programs in JSON for [OceanFit](https://github.com/bretlindquist/Oceanfit_iOS), a strength training app for iPhone and Apple Watch that I built in Swift and SwiftUI.

GitHub Pages serves these files, so a program can change without an app release. The app also ships with its own copies and works offline.

## Files

| File | Program in the app | Days | Sets |
| --- | --- | --- | --- |
| [`workout1.json`](workout1.json) | nSuns 5-Day LP | 5 | 163 |
| [`workout2.json`](workout2.json) | Not used by the current app | 4 | 128 |
| [`workout3.json`](workout3.json) | OceanFit 5-Day Functional Rebuild | 5 | 83 |
| [`workout4.json`](workout4.json) | OceanFit 5-Day Beach Body Aesthetics | 5 | 60 |
| [`workout5.json`](workout5.json) | OceanFit 5-Day Size & Strength Hybrid | 5 | 72 |

The app keeps its own program names, so the titles inside the files can differ. `privacy.html` and `support.html` are the app's privacy policy and support page.

Each file is served at `https://bretlindquist.github.io/OceanFit-Data/<file>`. The app uses these addresses, so don't rename or move the files.

## Format

Each file holds one program. `data` has one entry per set, and every value is a string:

```json
{
  "Day": "1",
  "Focus1": "Chest",
  "Focus2": "Triceps",
  "Exercise": "Bench",
  "Set": "1",
  "Percentage": "55",
  "Reps": "8",
  "Weight": "",
  "Rest": "90",
  "Duration": "",
  "Tags": "Compound",
  "Category": "Main",
  "Order": "1",
  "Note": ""
}
```

| Field | Meaning |
| --- | --- |
| `Percentage` | Percent of the lifter's one-rep max. Empty if the lifter picks the weight. |
| `Reps` | A number, a range such as `8-10`, or a short note such as `Till Failure` |
| `Rest` | Seconds of rest after the set. For anything but a plain number, the app uses 120 for main lifts and 75 for accessories. |
| `Category` | `Main` or `Accessory`. Main lifts come first. |
| `Order` | The exercise's place in the day, within its category |

## Checks in the app

The app only accepts a download that:

- decodes into its Swift model
- has at least 40 sets
- covers days 1 to 5, and no others
- has no repeated sets and no empty exercise names or set numbers

Anything else is ignored, and the app keeps the copy it has.
