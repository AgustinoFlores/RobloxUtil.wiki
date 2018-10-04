<div align = "center">
    <h2 align = "left">Table Functions</h2>
</div>

[](#top)
 - [copyTable](#copytable)
 - [indexOf](#indexof)
 - [insert](#insert)
 - [inTable](#intable)
 - [remove](#remove)
 - [removeValue](#removevalue)
 - [slice](#slice)
 - [splice](#splice)

***

### copyTable
##### refTable
Copies everything in the reference table and adds it to a new table. 
```lua
local arr = {"Hi", 2, 4, 6}
local arr2 = tables.copyTable(arr)
```

**Arguments**
- refTable (table)

**Returns**
- copiedTable (table)

[Back to top](#top)
***

### indexOf
##### tab, value
Searches the table for the index in which value is located. Returns the index if found, nil if not.
```lua
local arr = {"Hi", 2, 4, 6}
print(tables.indexOf(4)) --prints 3
```

**Arguments**
- tab (table)
- value (any)

**Returns**
- index (number or string)

[Back to top](#top)
***

### insert
##### tab,[index], value
Inserts value into a certain index. If the index is not defined then the value is inserted at the end of the table. The insert function with both the index and value works with number indexed tables and associative tables.
```lua
local arr = {"Hi", 2, 4, 6}
tables.insert(arr, 2, "we")
print(arr[2]) --prints "we"
```

**Arguments**
- tab (table)
- index (any, optional)
- value (any)

[Back to top](#top)
***

### inTable
##### tab, value
Searches the table to see if value is in the table. Returns true if value is found, false if it isn't.
```lua
local arr = {"Hi", 2, 4, 6}
print(tables.inTable(arr, 3)) --prints false
```

**Arguments**
- tab (table)
- value (any)

**Returns**
- true or false (boolean)

[Back to top](#top)
***

### remove
##### tab, index
Removes value from a certain index in a table. If the index is not in the table nothing happens. Works with both regular tables and associative tables.
```lua
local arr = {
  index1 = "Hi",
  index2 = "Okay",
  randomName = "Random string"
}
tables.remove(arr, "index2")
--[[
     ["index1"] = "Hi",
     ["randomName"] = "Random string"
]]
```

**Arguments**
- tab (table)
- index (any)

[Back to top](#top)
***

### removeValue
##### tab, value
Removes value from a table. Only removes the first instance of that value. If there are no values in the table that are like the value then this function won't do anything
```lua
local arr = {
  index1 = "Hi",
  index2 = "Okay",
  randomName = "Random string"
}
tables.removeValue(arr, "Okay")
--[[
     ["index1"] = "Hi",
     ["randomName"] = "Random string"
]]
```

**Arguments**
- tab (table)
- value (any)

[Back to top](#top)
***

### slice
##### tab, startIndex, endIndex
Selects a part of an array starting at startIndex and ending at endIndex, and returns the new array.
```lua
local arr = {1, 2, 3, 4, 5}
local newArr = tables.slice(arr, 1, 3)
--[[
newArr now contains:
     [1] = 1,
     [2] = 2,
     [3] = 3
]]
```

**Arguments**
- tab(table)
- startIndex(number)
- endIndex(number)

**Returns**
- newArr(table)

[Back to top](#top)
***

### splice
##### tab, startIndex, remove, [...]
Adds/removes items to/from an array, and returns the removed item(s). If remove is 0 no items are removed.
```lua
local arr = {1, 2, 3, 4, 5}
local removed = tables.splice(arr, 1, 3, "Hi", 10)
--[[
arr is now:
     [1] = 4,
     [2] = 5,
     [3] = "Hi",
     [4] = 10
removed contains:
     [1] = 1,
     [2] = 2,
     [3] = 3
]]
```

**Arguments**
- tab(table)
- startIndex(number)
- remove(number)
- ...(any number of arguments, optional)

**Returns**
- removed(table)

[Back to top](#top)
***