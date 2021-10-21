This is a key: `#key#`

Keys point to an array of stings in the grammar files. Can also point to custom values or variables. They can also be modified using [mods](https://github.com/polklabs/survey-of-the-month/wiki/Modifications)

Keys will be evaluated to a random string from the matching key array:

`#color#`
```
{
  "color": [
    "red", "orange", "green", "blue", "indigo", "violet"
  ]
}
```
`A #color# sky!` -> `A blue sky!`

Extra Examples:
* `#animal#` -> `dog`
* `#character#` -> `batman`
* `#color#` -> `blue`
* `#*#` -> a random key -> ???
