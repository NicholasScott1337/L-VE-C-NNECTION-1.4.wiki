#### Net:kickUser( id, reason )
###### [SERVER FUNCTION ONLY]
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Kicks a user from the server for the specified reason</dd></dl>

##### Parameters
> <dl><dt>ID</dt>
> <dd>Players id, string, compacted version of the clients ip and port</dd></dl>
> <dl><dt>Reason</dt>
> <dd>The reason for kicking the client, string, if nothing is provided it defaults to "Kicked by administrator"</dd></dl>

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Kicks a client by an admin
```lua
function adminRequestedKickClient( adminid, clientid, reason )
   if isAdmin( adminid ) == true then
      Net:kickUser( clientid, reason )
   end
end
```
> Kicks a user for "hacking"
```lua
function checkSpeedOfClient( rightspeed )
   for id,data in pairs( Net:connectedUsers() ) do
      local table = Net.users[id]
      if table.speed > rightspeed then
         Net:kickUser( id, "Speed Hacking...asshole o_O" )
      end
   end
end
```
