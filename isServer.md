#### Net:isServer()
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Checks if the current instance has been initialized as a server or client</dd></dl>

##### Parameters
> Nil

##### Returns
> <dl><dt>Boolean</dt>
> <dd>True if currently being run as a server, false if not</dd></dl>

###### Formats
> Nil

##### Examples
> Just a simple check to set a motd for the server
```lua
function love.load()
   if Net:isServer() == true then
      Net.motd = "Welcome to the damn server (-_-^)"
   end
end
```
> Checks and if so it will send to a client all ta messages
```lua
local table = { Yup = "Mhmm" }
function love.update()
   if Net:isServer() == true then
      Net:send( table, "print", nil, "31.54.116.21:27015" )
   end
end
```