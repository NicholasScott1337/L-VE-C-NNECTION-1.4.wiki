###### Tables
* **Net.client** -- _Table, stores info for the client_
* **Net.server** -- _Table, stores info for the server_
* **Net.commands** -- _Table, stores all registered commmands_
* **Net.users** -- _Table, stores all current users connected_

###### Variables
* **Net.client.ip** -- _String in the table "Net.client", ip of currently connected server, (nil if not connected)_
* **Net.client.port** -- _String in the table "Net.client", port of currently connected server, (nil if not connected)_
* **Net.server.port** -- _String in the table "Net.server", port server is currently listening on(nil if not listening)_
* **Net.SERVER** -- _Boolean, true if running as a server, false if running as a client_
* **Net.CLIENT** -- _Boolean, true if running as a client, false if running as a server_
* **Net.maxPing** -- _Integer, maxPing. For client to server connection_
* **Net.currentPing** -- _Integer, timekeeping, should never be edited_
* **Net.connected** -- _Boolean, true if connected/listening, false if not_
* **Net.null** -- **_Encoding variable, DO NOT MODIFY!!!_**
* **Net.one** -- **_Encoding variable, DO NOT MODIFY!!!_**
* **Net.defnull** -- **_Encoding variable, DO NOT MODIFY!!!_**
* **Net.defone** -- **_Encoding variable, DO NOT MODIFY!!!_**
