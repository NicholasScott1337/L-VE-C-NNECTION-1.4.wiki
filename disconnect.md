#### Net:disconnect()
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Disconnects from a server, if server it stops listening on a port</dd></dl>

##### Parameters
> Nil

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Disconnects from the server
```lua
function button.disconnect()
   Net:disconnect()
   AmIConnected = false
end
```
> Stops listening on port, this will cause clients to timeout
```lua
function event.error()
   Net:disconnect()
   print( "Uh Oh" )
end
```