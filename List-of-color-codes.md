Color codes are used in [translatable](Translating) event messages to change text color.
The color code itself is invisible, so `^1red text` would display only `red text`, colored red.

- Base colors:

| Code | Color |
| ------ | ------ |
| `^1` | `#F00` Red |
| `^2` | `#0F0` Green |
| `^3` | `#FF0` Yellow |
| `^4` | `#00F` Blue |
| `^5` | `#0FF` Cyan |
| `^6` | `#F0F` Magenta |
| `^7` | `#FFF` White |
| `^8` | `#FFF8` Half transparent white |
| `^9` | `#888` Light gray |
| `^0` | `#000` Black |
| `^xRGB` | `#RGB` Custom color |

- Notification colors:

| Code | Color | Corresponding [CVar](CVars) |
| ------ | ------ | ------ |
| `^TC` | Team color | - |
| `^BG` | Default color | `hud_colorset_background` |
| `^N`  | "none", resets to white | - |
| `^F1` | foreground/normal color 1 | `hud_colorset_foreground_1` |
| `^F2` | foreground/normal color 2 | `hud_colorset_foreground_2` |
| `^F3` | foreground/normal color 3 | `hud_colorset_foreground_3` |
| `^F4` | foreground/normal color 4 | `hud_colorset_foreground_4` |
| `^K1` | "kill" color 1 | `hud_colorset_kill_1` |
| `^K2` | "kill" color 2 | `hud_colorset_kill_2` |
| `^K3` | "kill" color 3 | `hud_colorset_kill_3` |
