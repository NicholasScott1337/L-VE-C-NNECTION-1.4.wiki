#### Net:commandsRegistered()
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Gets all the currently registered commands in the database</dd></dl>

##### Parameters
> None

##### Returns
> <dl><dt>Table</dt>
> <dd>All currently registered commands</dd>

###### Table Format
```lua
local function Test()
    print( "We just done it!" )
end
```
| String | = | Function |
| --- | --- | --- |
| `"print"` | = | `Test()` |

##### Examples
> Replaces every function in the table with print( "Mwahaha" )
```lua
function love.load()
   for name,func in pairs( Net:commandsRegistered() ) do
      func = function() print( "Mwahaha" ) end
   end
end
```
> Adds a "Nick" to the beginning of every command in the database, "print" becomes "Nickprint"
```lua
function love.load()
   for name,func in pairs( Net:commandRegistered() ) do
      name = "Nick"..name
   end
end
```

