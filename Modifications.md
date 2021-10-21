When a key `#value.{mod}#` is parsed mods can also be included, such as capitalization and adding a s to words.

| Mod        | From     | To       | Description                                |
| ---------- | -------- | -------- | ------------------------------------------ |
| capitalize | `andrew` | `Andrew` | Capitalizes the first letter of the string |
| a          | `orange` | `an orange` | Adds an `a`/`an` at the beginning of the string |
| ed         | `happen` | `happened` | Adds an `ed`/`d` to the string |
| s          | `test`   | `tests`  | Adds an `s`/`es` to the string |
| possessive | `andrew` | `andrew's` | Adds a possessive s to the string |
| range      | `1_100_5_3` | `045` | Gets a random number inclusive `start_stop_step_pad`. Will round number to nearest step, will pad number to X digits. Only _start_ and _stop_ are required (`5_50` is a valid mod) |