Variables and placeholders are codes that will be replaced with something else in the final [translated](Translating) text.

| Code | Replaced with |
| ------ | ------ |
| `\n` | New line |
| `^TT` | Team color name (e.g. "Red"). Will be replaced with one of the strings that has the `TEAM^`, `KEY^`, `GENERATOR^`, or `FLAG^` [prefix](List-of-translation-prefixes) |
| `^COUNT` | Countdown number, usually with a unit (e.g. "5 seconds") |
| `%s` | Arbitrary text |
| `%d` | Whole number |
| `%f` | Floating-point number |
| `%.*f` | Floating-point number |
| `%.1f` | Floating-point number (1 decimal place) |
| `%.2f` | Floating-point number (2 decimal places) |

There are some extra `%` words which are also replaced by the code, such as `%h` turning into the player's health, `%a` for armor, and `%l` for location.
These should not be altered.

This is related to [the color codes](List-of-color-codes).
