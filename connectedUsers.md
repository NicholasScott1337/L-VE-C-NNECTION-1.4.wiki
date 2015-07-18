#### Net:connectedUsers()
###### [SERVER FUNCTION ONLY]
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Gets all currently connected users in the database</dd></dl>

##### Parameters
> None

##### Returns
> <dl><dt>Table</dt>
> <dd>All currently connected users</dd></dl>

###### Table Format
> Table is a table the server can store data in for a single client
```lua
local PlayerData = {}
   PlayerData.Ping = 74
   PlayerData.Color = 2
```
| Player ID | = | Table |
| --- | --- | --- |
| "31.204.45.16:17584" | = | PlayerData |

##### Examples
> Constantly kicks anyone who joins, every times love.update runs it kicks anyone in the server
```lua
function love.update()
   for id,data in pairs( Net:connectedUsers() ) do
      Net:kickUser( id, "Just Cause, That's why" )
   end
end
```
> Sends the client his own table from the server, not really sure what this could be good for.. Maybe syncing data???
```lua
function love.update()
   for id,data in pairs( Net:connectedUsers() ) do
      Net:send( data, "syncData", nil, id )
   end
end
```