# Magic 8 layer order

ZMK checks active layers from the highest ID down. The macOS GACS overlay
sits immediately above QWERTY so both modes can reach the same Magic,
Factory, mouse and typing layers. Transparent GACS positions use QWERTY.

| IDs | Layers in declaration order |
| --- | --- |
| 0–2 | macOS QWERTY (CAGS), GACS overlay, Typing |
| 3–10 | CAGS finger layers |
| 11–18 | GACS finger layers |
| 19–25 | Cursor, Number, Function, Emoji, World, Symbol, System |
| 26–29 | GACS Cursor, Number, Function, Symbol |
| 30–34 | Mouse, Fine, Slow, Fast, Warp |
| 35–38 | Factory, Lower, GACS Lower, Magic |
| 39–40 | Linux QWERTY, Typing |
| 41–48 | Linux finger layers |
| 49–55 | Linux Cursor, Number, Function, Emoji, World, Symbol, System |
| 56–60 | Linux Mouse, Fine, Slow, Fast, Warp |
| 61–63 | Linux Factory, Lower, Magic |

Keep the IDs in [helpers.dtsi](app/boards/arm/glove80/includes/helpers.dtsi)
in the same order as the nodes included by
[glove80.keymap](app/boards/arm/glove80/glove80.keymap). Combo filters and
Magic shortcuts use symbolic names. The three-thumb reset excludes both
Magic layers.
