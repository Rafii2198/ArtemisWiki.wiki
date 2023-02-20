# About
Artemis Functions are used to display dynamic information inside Info Boxes. Functions can take multiple arguments to modify their output, as well as a formatting symbol to format the data.

For more technical info, visit [[Class and package structure]] page.

# Function Structure
All Functions follow generic structure:
```
FUNCTION_NAME(ARG1;ARG2;...;ARGX:FORMAT)
```
- `FUNTION_NAME` - The unique name of a Function, can be replaced by an alias.
- `ARG1;ARG2;...;ARGX` - List of Arguments inside brackets (`()`) separated using semicolons (`;`). Either none or all arguments must be provided. Provided argument needs to be an appropriate data type (see [Data Types](#data-types)).
- `:FORMAT` - Only applicable to functions that return numbers. Placing a colon (`:`) at the end of the function followed by `F` letter or any number as well as their combination will format the output accordingly
  - Any number - Providing a number will display that many decimal places.
  - `F` - Providing `F` letter will format the output with commas (`,`) and dots (`.`) accordingly to the user locale.
  - The default format is `:0`

# Data Types
Several data types can be used by Functions, providing a wrong type than expected will result in an error.
The list of data types:
- String - Text, must be wrapped in quotation marks (`""`). Example: `"Hello Artemis!"`
- Number - A decimal number. Decimal places are indicated via dot (`.`). Example `123.006`
- Boolean - Either `true` or `false`.

# Usage in Info Boxes
Info Boxes contain an `content` config value, this value is displayed as text in the appropriate Info Box.
Everything wrapped in curly brackets (`{}`) will evaluate into normal text, that functions as well mathematical operations
Info Boxes support [Java Formatting Codes](https://minecraft.fandom.com/wiki/Formatting_codes#Color_codes), except the Section Sign (`§`) is replaced by Ampersand (`&`).

Examples:
- `{XP}/{XP_MAX}` - The visible result will be your current about of XP and your needed XP to level up separated with `/` symbol.
- `&c{X}  &9{Y}  &a{Z}`- Your current coordinates colored in red blue and green respectively.
For community made Info Boxes, visit the Wynntils Discord.