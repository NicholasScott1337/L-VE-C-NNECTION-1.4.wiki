#### Net:update( dt )
---
##### Description
> <dl><dt>Call-Only</dt>
> <dd>Call this in an ACTIVE love.update() funciton</dd></dl>

##### Parameters
> <dl><dt>DT</dt>
> <dd>Delta-Time, you MUST pass this for the module to work</dd></dl>

##### Returns
> Nil

###### Formats
> Nil

##### Examples
> Call this in an active love.update() YOU MUST DO THIS FOR THE ENTIRE LIBRARY TO WORK
```lua
Net = include( "modules.net" )
function love.update( dt )
   Net:update( dt )
end
```