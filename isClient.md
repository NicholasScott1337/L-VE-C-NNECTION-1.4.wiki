#### Net:isClient()
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Checks if the current instance has been initialized as a client or server</dd></dl>

##### Parameters
> Nil

##### Returns
> <dl><dt>Boolean</dt>
> <dd>True if currently being run as a client, false if not</dd></dl>

###### Formats
> Nil

##### Examples
> Just a simple check to set a join message for the client, prints to console "Yee we connected to 31.24.221.25:20017"
```lua
function Net.event.client.connect( ip, port )
   if Net:isClient() == true then
      print( "Yee we connected to "..ip..":"..port )
   end
end
```
> Hehehe, Little exploit I just found in my code xD I'll fix it in my next update, it will spam the server when they kick us xD
```lua
function love.update()
   if TheyKickedUsRageModeLeet == true then
      local table = {}
      Net:send( table, "print", "You mutha fukas kicked me :(, I know lua bitches you gonna get hacked by    this 1337 H4CK3R, I'm gonna block your ports from razer synapse and annialate your moms routher so bad she gonna neva let you on yur pc ever again, here coms my epic port block!" )
   end
end
function Net.event.client.kickedFromServer()
   if Net:isClient() == true then -- Ok so I went above and beyond for this example, but ye xD, there it is :P
      TheIp = Net.client.ip
      ThePort = Net.client.port
      TheyKickedUsRageModeLeet = true
   end
end
```