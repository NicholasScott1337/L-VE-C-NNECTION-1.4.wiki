#### Net:connect( ip, port )
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Connects to a server if client, if server it listens on a port</dd></dl>

##### Parameters
> <dl><dt>IP</dt>
> <dd>IP of the server you're connecting to, if running as server this should be Nil</dd></dl>
> <dl><dt>PORT</dt>
> <dd>Port of the server you're connecting to, if you're running as server this is the port you want to listen on</dd></dl>

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Starts listening on port 10075 after starting
```lua
Net = include( "modules.net" ) 
function love.load()
   Net:init( "server" ) 
   Net:connect( 10075 )
end
```
> Connects to server after starting
```lua
Net = include( "modules.net" ) 
function love.load()
   Net:init( "client" ) 
   Net:connect( "74.154.22.26", 10075 )
end
```