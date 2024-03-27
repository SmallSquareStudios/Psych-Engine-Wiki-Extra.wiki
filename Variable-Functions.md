# String Functions

### stringStartsWith(str:String, start:string)

Checks to see if a string starts with something. Returns true if it does.

`str` - The string variable name.

`start` - The character to check for.

### stringEndsWith(str:String, start:string)

Checks to see if a string ends with something. Returns true if it does.

`str` - The string variable name.

`start` - The character to check for.

### stringSplit(str:String, split:string)
Splits the string onto a table.

`str` - The string that you want to split.
`split` - The split identifier that you want to use.

Example: Using stringSplit('name', 'a'), will split a string into parts, with the splits happening every time 'a' is detected in the string.

### stringTrim(str:String)
Trims the string.

`str` - The string that you want to trim.

**As of 0.7.1h, I couldn't figure out how `stringSplit` or `stringTrim` work. So it might not be a real function.**