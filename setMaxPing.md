#### Net:setMaxPing( ping )
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Sets the max ping for the server or client, if not set defaults to 100 client, 300 server</dd></dl>
> If you're running as a client this should be at LEAST half what the server expects of you, this is how long until the server kicks a client. IE. server: 100 PING; client: 50 PING

##### Parameters
> <dl><dt>Ping</dt>
> <dd>Ping you want to set it to, integer, will fail if nothing is provided</dd></dl>

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Sets the max ping after initializing the server
```lua
Net = include( "modules.net" )
function love.load()
   Net:init( "Server" )
   Net:setMaxPing( 100 )
   Net:connect( 20025 )
end
```
> Sets the max ping after initializing the client
```lua
Net = include( "modules.net" )
function love.load()
   Net:init( "Client" )
   Net:setMaxPing( 50 )
   Net:connect( "75.116.25.41", 20025 )
end
```