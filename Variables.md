Variables can be used to store values for later use. They are always at the very beginning of strings and are of the format `[variable_name:value]`. A string starting with `[keyName:#value#]` will be can later be accessed by `#keyName#`

Keys (#key#) in variables are calculated at the time they're found, you can also save static values. This allows one variable to be used multiple times and always return the same value.

`[personA:#person#][jobA:#career#]You're writing a job reference for #personA.capitalize# to be accepted as #jobA.a#. It asks: What is #personA.capitalize.possessive# greatest area that needs improvement re #jobA#? What do you put?"`


Variables are globally defined, once one has been parsed it can be used anywhere in the current grammar.

- ```
  "origin": ["You're off to fight #fighter# but can't find your #fighter_weapon#!],
  "fighter": ["[fighter_weapon:sword]Dragon", "[fighter_weapon:slingshot]Goliath"]
  ```
- Origin is parsed, then fighter, then fighter_weapon is saved, then fighter_weapon is parsed

### Allowed Characters
* Variable names: a-z, A-Z, 0-9 and _
* Variable values: any except `]`