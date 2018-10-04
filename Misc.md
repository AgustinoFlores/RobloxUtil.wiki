<div align = "center">
     <h2 align = "left">Misc Functions</h2>
</div>

[](#top)
- ### Main Functions
  - [convertFromString](#convertfromstring)
  - [debounce](#debounce)
  - [switch](#switch)
- ### Scaling Functions
  - [offset](#offset)
  - [scale](#scale)
  - [size](#size)
- ### Instance Functions
  - [createValue](#createvalue)
  - [clearChildren](#clearchildren)
- ### Team Functions
  - [getPlayersByTeam](#getplayersbyteam)
  - [randomizeTeam](#randomizeteam)

***

### convertFromString
##### val
Converts the given string value into it's data type counterpart.

```lua
  local bool = "true"
  print(convertFromString(bool)) --prints true
```

**Arguments**
- val(string)

**Returns**
- value(any)

***

### debounce
##### func
Debounces the given function, normally used for clicked and touched events. (Credit to Roblox for the original code)

```lua
  function onTouched(hit)
      print("This part was touched by " .. hit.Name)
  end
  
  part.Touched:Connect(debounce(onTouched))
```

**Arguments**
- func(function)

***

### debounce
##### func
Debounces the given function, normally used for clicked and touched events. (Credit to Roblox for the original code)

```lua
  function onTouched(hit)
      print("This part was touched by " .. hit.Name)
  end
  
  part.Touched:Connect(debounce(onTouched))
```

**Arguments**
- func(function)

***

### switch
##### value
Lua implemented switch case statement. Compares value to the indexes in the table. Returns the given value of the index it matches. If value doesn't equal an index then it returns the default value. If there is no default value then it returns nil. If one of the assigned values to an index is a function then that function will run. Currently supports number, string, boolean, and nil/null. Currently does not support Objects, tables and players.

```lua
  --Checking numbers
  local var = 5
  local val = switch(var){
      ["3"] = "Hi",
      ["4"] = "Bye",
      ["5"] = "Match",
      default = "Bummer"
  }

  print(val) --prints Match

  --Checking different functions
  local var = "here"
  switch(var){
    ["There"] = function()
        print("Here we go")
    end,

    ["here"] = function()
        print("This is the one")
    end,

    default = "Bummer"
  }
  --This would print "This is the one"
```

**Arguments**
- var (any)

**Returns**
- value (any)

***

### offset
##### x, y
Returns a UDim2 with the given offsets.

```lua
  print(offset(20, 20)) --prints {0, 20, 0, 20}
```

**Arguments**
- x(number)
- y(number)

**Returns**
- size(UDim2)
***

### scale
##### x, y
Returns a UDim2 with the given scales.

```lua
  print(scale(.2, .4)) --prints {.2, 0, .4, 0}
```

**Arguments**
- x(number)
- y(number)

**Returns**
- size(UDim2)

***

### size
##### xScale, xOffset, yScale, yOffset
Shorthand for UDim2.new()

```lua
  print(size(.2, 20, .4, 20)) --prints {.2, 20, .4, 20}
```

**Arguments**
- xScale(number)
- xOffset(number)
- yScale(number)
- yOffset(number)

**Returns**
- size(UDim2)

***

### createValue
##### valType, [parent], name, value
Creates a new Instance value of the type valType with name name and a value of value. Parent is optional.

```lua
  local numberVal = createValue("NumberValue", workspace, "MyNum", 5)
  local stringVal = createValue("StringValue", "MyString", "Hello World!")
```

**Arguments**
- valType(string)
- parent(Instance, optional)
- name(string)
- value(any)

**Returns**
- value(Instance)

***

### clearChildren
##### inst, [exempt]
Clears children of an instance. If exempt is given then it will clear all children besides the exempt values.

```lua
  clearChildren(workspace, {"Model"}) --Will clear everything in workspace besides items called Model
```

**Arguments**
- inst(Instance)
- exempt(table, optional)

***

### getPlayersByTeam
##### ...
Gets all players from the given teams and returns them in a table.

```lua
  local players = getPlayersByTeam(game.Teams.Blue, game.Teams.Red)
```

**Arguments**
- ... (Team)

**Returns**
- players(table)

***

### randomizeTeam
##### playersTable, teams
Randomizes  the teams for the players in playersTable. If there is only one team then all the players will be assigned to that team.

```lua
  local players = game.Players:GetPlayers()
  local redTeam = game.Teams.Red
  local blueTeam = game.Teams.Blue

  randomizeTeam(players, {redTeam, blueTeam})
```

**Arguments**
- playersTable(table)
- teams(table)

***