#### Net:registerCMD( cmd, func )
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Register a command for the other end of the network to be able to run on this end, IE. Register a command of "killme" on the server, the client can then issue that command to the server and the server recognizes it and kills the client who ran the cmd</dd></dl>

##### Parameters
> <dl><dt>CMD</dt>
> <dd>The command you want to register, string, IE, "killme"</dd></dl>
> <dl><dt>func</dt>
> <dd>The function you want to run when a client issues the cmd, gets passed the raw table, parameters, id, deltatime</dd></dl>

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Registers a command server side for clients to run, then runs it from a client
```lua
--Server
Net:registerCMD( "KillMe", function( table, param, id, dt )
   killUser( id )
end )
--Client
local table = {}
Net:send( table, "KillMe", Nil ) -- This will kill them
```
> Registers a command client side for the server to run, then runs it from a server
```lua
--Client ID:"31.224.116.12:10057"
Net:registerCMD( "print", function( table, param, dt )
   print( "Server: "..param )
end )
--Server
local table = {}
Net:send( table, "print", "Hello", "31.224.116.12:10057" ) -- This prints to their console "Hello"
```