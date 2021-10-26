Questions rely on two main components, the question and the possible answers (choices).

The main question text is determined by the string interpolation result (Tracery) and the properties of the question are determined by variables that are saved while generating that question.

You can find a fancy version of the grammar with highlighting [here](https://survey.polklabs.com/grammar)

***

In the grammar there are certain reserved variable names that server different purposes.
1. `type`
    
    Determines how the answers are displayed. Options for this are:
    - `text`: A simple text box
    - `multi`: A multiple choice question
    - `check`: A list of check boxes
    - `rank`: A list of items that allows dragging and dropping
    - `date`: A date picker
    - `time`: A hour:minute AM/PM option
    - `scale`: A list of radio buttons that allow rating items 1-5
    - `madlib`: Used for 'Get Question By Type' button, alias to `text` 

2. `key`

    Tells the generator which string list to use for the answer choices. For `[key:animal]` will return choices of `cat`, `dog`, `moose`. This value is the similar to grammar keys #animal# without the #. You can also have a list of keys separated by commas `[key:animal,person,actor,bird]`, the generator will pick a random option but allow the user to choose between the values in the list. Currently this does not support [mods](https://github.com/polklabs/survey-of-the-month/wiki/Modifications) but all answers are passed through the `capitalize` mod before storing.

3. `count`

    This tells the generator how many answer choices to create. If there is a `key` set and this value is not set it will be a random number between 4-8. If there is no `key` set it will be 0 and return an answer array of `['Answer']` (for `text` questions). A value of `-1` will return every value in the key's array: `[key:season][count:-1]` will result in `["spring", "summer", "fall", "winter"]`

4. `other`

   Only used on multiple choice questions, this `true` or `false` value tells the generator if the multiple choice question should allow the user to enter and `other: ___` text value.

5. `tag`

   Adds the specific tag to that string and all possible resulting strings. Is a comma separated list `[tag:books,movies,tv]` See [tags] for more details.

6. `format`

   Sets the string that will be used as the final presentation display format. Useful for creating questions similar to madlibs. The strings use interpolation to replace `{0} {1} {2}` with the users answers: `answer1 answer2 answer3`. This works differently for different question types, multiple choice question have multiple answer choices but only emit one answer value, Check box answers only emit values for the boxes the user checks. Other values like `{person}` (which returns the name of whomever answered that question) can also be used with more to come.
   Examples of this value can be seen [here](https://github.com/polklabs/survey-of-the-month/blob/main/data/madlib.jsonc)