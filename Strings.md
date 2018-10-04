<div align="center">
  <h2 align="Left">String Functions</h2>
</div>

[](#top)
 - [charAt](#charat)
 - [endsWith](#endswith)
 - [firstToUpper](#firsttoupper)
 - [split](#split)
 - [startsWith](#startswith)
 - [toArray](#toarray)
 - [trim](#trim)

***

### charAt
##### str, index
Gets the character in a string at the specified index. Will error if the index is not in bounds.
```lua
local str = "Hello"
print(strings.charAt(str, 2)) --prints e
```

**Arguments**
- str (string)
- index (number)

**Returns**
- str (string)

[Back to top](#top)
***

### endsWith
##### str, pattern
Checks if the end of the string ends with a specific pattern. Returns true if it does, false if it doesn't.
```lua
local str = "Hello it's me"
print(strings.endsWith(str, "me")) --prints true
```

**Arguments**
- str (string)
- pattern (string)

**Returns**
- true or false (boolean)

[Back to top](#top)
***

### firstToUpper
##### str
Returns the same string with the first letter being uppercase.
```lua
local str = "hello it's me"
print(strings.firstToUpper(str)) --prints "Hello it's me"
```

**Arguments**
- str (string)

**Returns**
- str (string)

[Back to top](#top)
***

### split
##### str, sep
Splits the string into an array of substrings, separated at sep. 
```lua
local str = "hello it's me"
local arr = strings.split(str, " ")
--[[
 The array contains:
   [1] = "hello"
   [2] = "it's"
   [3] = "me"
]]
```

**Arguments**
- str (string)
- sep (string)

**Returns**
- substrings (table)

[Back to top](#top)
***

### startsWith
##### str, pattern
Checks if the start of the string starts with a specific pattern. Returns true if it does, false if it doesn't.
```lua
local str = "Hello it's me"
print(strings.startsWith(str, "Hello")) --prints true
```

**Arguments**
- str (string)
- pattern (string)

**Returns**
- true or false (boolean)

[Back to top](#top)
***

### toArray
##### str
Converts the string into a table of strings with each index representing a letter.
```lua
local str = "Hello"
local arr = strings.toArray(str)
--[[
    [1] = "H"
    [2] = "e"
    [3] = "l"
    [4] = "l"
    [5] = "o"
]]
```

**Arguments**
- str (string)

**Returns**
- substrings (table)

[Back to top](#top)
***

### trim
##### str, pattern
Removes the first instance of pattern from the string and returns the new string. If no pattern is found the initial string is returned
```lua
local str = "Hello it's me"
print(strings.trim(str, " me")) --prints "Hello it's"
```

**Arguments**
- str (string)
- pattern (string)

**Returns**
- str (string)

[Back to top](#top)
***