#### Net:init( type )
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Initializes the network module</dd></dl>

##### Parameters
> <dl><dt>Type</dt>
> <dd>Tells the module whether to load as a server or client, string, "server" or "client"</dd></dl>

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Initializes as a client, and connects to a server
```lua
Net = include( "modules.net" )
function love.load()
   Net:init( "client" )
   Net:connect( "72.15.116.24", 10057 )
end
```
> Initializes as a server, and listens on port 10057
```lua
Net = include( "modules.net" )
function love.load()
   Net:init( "server" )
   Net:connect( 10057 )
end
```