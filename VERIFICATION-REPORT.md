# Magic 8 verification

Static checks of both Glove80 keymap entry points covered the following.

- Each of the 64 unique layer names matches its declared ID and has 80 bindings.
- Both Magic keys select CAGS, GACS and Linux from each base.
- Each of the 24 home-row holds activates and releases its own finger layer.
- GACS passes shared positions through to QWERTY. E, I, C and comma are plain
  keys in GACS and Linux.
- Each utility lock can be released at its activation position.
- Both three-thumb reset chords target the appropriate OS outside Magic.

## Repeat before deploying

Build both halves with `nix-build -A glove80_combined --no-out-link`.
A successful build cannot verify the keyboard's physical timing or Bluetooth
behavior. On hardware, check both hands in each mode using the
[shortcut table](MAGIC-8-USER-GUIDE.md). Test an opposite-hand modifier
chord, a same-hand roll after the hold timeout, Space for Symbol, mouse
speed changes, Lower locks, the reset chords and Factory exit.
