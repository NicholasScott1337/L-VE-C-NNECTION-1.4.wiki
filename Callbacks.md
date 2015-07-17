###### Client Callbacks( Client only )
* **Net.event.client.connect( ip, port )** -- _Triggered when you connect to a server, passes the: ip, ip of the server; port, port of the server._
* **Net.event.client.receive( data, dt, cmd, param )** -- _Triggered when you receive a packet from the server, passes the: Data, raw table received from the server; DT, deltatime, the deltatime of love.update(); CMD, the command the server wants to run on the client; Param, the parameters of the servers command._
* **Net.event.disconnect()** -- _Triggered when you disconnect from a server, passes nothing._
* **Net.event.client.cmdRegistered( cmd, func )** -- _Triggered when a command is registered, passes the: cmd, command registered; func, function the command runs._
* **Net.event.client.send( table, cmd, param )** -- _Triggered when a packet is sent to the server, passes the: table, raw table with any extra data sent; cmd, command you want to run on the server; param, parameters to your command._
* **Net.event.client.kickedFromServer( reason )** -- _Triggered when you are kicked from the server, passes the: reason, reason you were kicked from the server._

###### Server Callbacks( Server only )
* **Net.event.server.userConnected( id )** -- _Triggered when a client connects, passes the: id, id of the client connecting._
* **Net.event.server.userDisconnected( id )** -- _Triggered when a client disconnects, passes the: id, id of the client disconnecting._
* **Net.event.server.userTimedOut( id )** -- _Triggered when a client times out, passes the: id, id of the client disconnecting._
* **Net.event.server.userKicked( id, reason )** -- _Triggered when a client gets kicked, passes the: id, id of the client kicked; reason, reason they were kicked._
* **Net.event.server.receive( data, dt, id, cmd, param )** -- _Triggered when you receive a packet from a client, passes the: data, raw table sent by client; dt, deltatime of love.update(); id, id of the client sending the packet; cmd, command they want to run; param, parameters of the command they sent._
* **Net.event.server.connect( port )** -- _Triggered when you start listening on a port for packets, passes the: port, port you're listening on._
* **Net.event.server.disconnect()** -- _Triggered when you stop listening on a port, passes nothing._
* **Net.event.server.cmdRegistered( cmd, func )** -- _Triggered when a command is registered, passes the: cmd, command you're registering; func, function to be run when command is called._
* **Net.event.server.send( table, cmd, param, id )** -- _Triggered when you send a packet to a client, passes the: table, raw table of data sending to client; cmd, command you want to issue on the client; param, parameters of the command you're running; id, id of the client you sent to._
