Sometimes you only have a small number of options and don't want to create a whole new key and string array. That's where inline choices come in.

Inline choices always start with `^$` and end with `$` and choices are separated by `:`. $ and : can be included in inline using escape character `\\`.

Inline choices allow all characters or no characters.

- Formatted as `^$optionA:optionB$`. Examples:
    - `"Last ^$show:movie$ you watched?"` -> "Last show you watched?" OR "Last movie you watched"
    - `"Could you fight ^$#animal.a#:#character#$?"` -> "Could you fight a duck" OR "Could you fight Dwight K. Schrute"
    - `Hello^$:, How are you$?` -> "Hello?" OR "Hello, How are you?"
    - `^$I have \\$100:I'm broke$` -> "I have $100" OR "I'm broke"
    - `^$Testing\\:1:Done$` -> "Testing:1" OR "Done"
- Choices are applied before everything else.
    - `[type:mulit][key:^$character:animal:singer$]Choose your protector.` becomes `[type:multi][key:animal]Choose your protector.` before we start to parse temporary values
