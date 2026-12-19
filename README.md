# zmk-config-corne

ZMK firmware config for a wireless Corne (42 keys, nice!nano v2 controllers).

## Keymap

Hold a thumb key to switch layers. A key written as `D / Ctrl` types `D` when
tapped and acts as `Ctrl` when held. `·` falls through to the base layer, and
**held** marks the thumb key you are holding to reach that layer.

### 0 · Base

|       |   |   |          |           |   | │ |   |           |          |   |   |      |
|-------|---|---|----------|-----------|---|---|---|-----------|----------|---|---|------|
| Tab   | Q | W | E        | R         | T | │ | Y | U         | I        | O | P | Bksp |
| -     | A | S | D / Ctrl | F / Shift | G | │ | H | J / Shift | K / Ctrl | L | ; | '    |
| Alt   | Z | X | C        | V         | B | │ | N | M         | ,        | . | / | Esc  |
|       |   |   | Super    | Tab / L3  | Enter / L1 | │ | Space | Bksp / L2 | Esc |   |   |      |

### 1 · Lower: numbers (hold Enter)

|   |   |   |       |      |          | │ |       |    |   |   |   |   |
|---|---|---|-------|------|----------|---|-------|----|---|---|---|---|
| · | · | · | ·     | ·    | ·        | │ | *     | 7  | 8 | 9 | + | · |
| · | · | · | ·     | =    | ·        | │ | /     | 4  | 5 | 6 | - | · |
| · | · | · | ·     | ·    | ·        | │ | %     | 1  | 2 | 3 | / | · |
|   |   |   | Super | Tab  | **held** | │ | Space | 0  | Esc |   |   |   |

### 2 · Raise: symbols, arrows, Bluetooth (hold Backspace)

|   |    |   |       |     |       | │ |       |          |      |          |   |   |
|---|----|---|-------|-----|-------|---|-------|----------|------|----------|---|---|
| · | $  | @ | #     | !   | &     | │ | BT 0  | BT 1     | BT 2 | BT clear | · | · |
| · | \\ | · | ·     | ·   | \|    | │ | ←     | ↓        | ↑    | →        | · | · |
| · | ~  | · | ·     | ·   | \`    | │ | ·     | ·        | ·    | ·        | · | · |
|   |    |   | Super | Tab | Enter | │ | Space | **held** | Esc  |          |   |   |

`BT 0`–`BT 2` pick a Bluetooth profile; `BT clear` forgets the pairing on the
current one.

### 3 · Symbol: brackets and punctuation (hold Tab)

|   |   |   |       |          |       | │ |       |      |   |   |   |   |
|---|---|---|-------|----------|-------|---|-------|------|---|---|---|---|
| · | · | · | ·     | ·        | ·     | │ | {     | <    | / | > | } | · |
| · | · | # | :     | =        | !     | │ | !     | (    | ' | ) | ; | · |
| · | · | · | ·     | -        | ·     | │ | ·     | [    | " | ] | · | · |
|   |   |   | Super | **held** | Enter | │ | Space | Bksp | Esc |   |   |   |

## Building and flashing

Every push builds the firmware in GitHub Actions. Download the
`firmware` artifact from the run, then for each half: plug it in, double-tap
reset so it mounts as `NICENANO`, and copy that half's `.uf2` file onto it.

`config/corne.conf` turns off the Bluetooth 2M PHY, which keeps the link to
Intel Bluetooth adapters from dropping every few seconds.
