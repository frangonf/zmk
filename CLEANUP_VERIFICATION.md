# Glove80 QWERTY cleanup

The keymap keeps 25 layers per OS. It removes Enthium, Engrammer, Engram,
Dvorak, Colemak, ColemakDH and Gaming from each OS.

| OS | QWERTY | Typing | Factory | Lower | Magic |
| --- | ---: | ---: | ---: | ---: | ---: |
| macOS | 0 | 1 | 22 | 23 | 24 |
| Linux | 25 | 26 | 47 | 48 | 49 |

## Static checks

Preprocessing the custom Glove80 definitions, behaviors, combos and layer
files with `cpp` confirmed the following.

- Each of the 50 layers has 80 bindings and matches its ID in `helpers.dtsi`.
- Both QWERTY home rows and the four extended Ctrl positions match the
  bindings before cleanup at `76783550`. The comparison covered all eight
  combinations of `ENFORCE_BILATERAL`, `ENFORCE_BILATERAL_LINUX` and
  `MACOS_CAGS_EXTEND`.
- The 21 combo definitions have explicit layer scopes. On either hand,
  T1 + T2 + T3 targets the current OS's QWERTY layer from every layer
  except Magic. Caps Word only applies on macOS QWERTY.
- Magic selects the current or opposite OS's QWERTY layer and toggles
  the current OS's Factory layer. Factory's Lower key targets the same OS
  on both hold and double tap.

## Firmware and hardware checks

These checks cover macro expansion and binding targets. They do not
establish build success or on-device behavior. Before flashing, build both
halves with `nix-build -A glove80_combined --no-out-link`. On hardware, check
home-row holds, OS switching, the two reset chords, Factory and Lower.
