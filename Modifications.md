When a key `#value.{mod}#` is parsed mods can also be included, such as capitalization and adding a s to words.

Mods multiple mods can be used at once and will be evaluated in the order written, `#value.{one}.{two}.{three}#`

Examples:
* `#1_10.range.ord#` -> `3rd`
* `#name.capitalize.possessive#` -> `Andrew's`

| Mod        | From        | To                | Description                                     |
| ---------- | ----------- | ----------------- | ------------------------------------------      |
| capitalize | `andrew`    | `Andrew`          | Capitalizes the first letter of the string      |
| cap        | `word`      | `WORD`            | Makes text all capitals                         |
| a          | `orange`    | `an orange`       | Adds an `a`/`an` at the beginning of the string |
| ed         | `happen`    | `happened`        | Adds an `ed`/`d` to the string                  |
| ing        | `forget`    | `forgetting`      | Adds an `ing` to the string. Hit or miss when doubling the final consonant |
| s          | `test`      | `tests`           | Adds an `s`/`es`/`ies` to the string            |
| possessive | `andrew`    | `andrew's`        | Adds a possessive s to the string               |
| range      | `1_100_5_3` | `045`             | Gets a random number inclusive `start_stop_step_pad`. Will round number to nearest step, will pad number to X digits. Only _start_ and _stop_ are required (`5_50` is a valid mod)                 |
| num        | `10000`     | `10,000`          | Adds commas to numbers. String must be a simple number |
| ord        | `2`         | `2nd`             | Adds st, nd, rd, th to number                   |
| html_i     | `test`      | <i>`test`</i>     | Wraps text in \<i> _italics_ tag                |
| html_b     | `test`      | <b>`test`</b>     | Wraps text in \<b> **bold** tag                 |
| html_em    | `test`      | <em>`test`</em>   | Wraps text in \<em> <em>emphasis</em> tag       |
| html_s     | `test`      | <s>`test`</s>     | Wraps text in \<s> ~~strikethrough~~ tag        |
| html_sub   | `test`      | <sub>`test`</sub> | Wraps text in \<sub> <sub>subscript</sub> tag   |
| html_sup   | `test`      | <sup>`test`</sup> | Wraps text in \<sup> <sup>superscript</sup> tag |
| html_u     | `test`      | <u>`test`</u>     | Wraps text in \<u> <u>underline</u> tag         |
| html_h     | `test`      |                   | Wraps text in \<h2> header tag                  |   