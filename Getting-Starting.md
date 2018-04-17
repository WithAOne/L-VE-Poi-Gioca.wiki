Getting Started:

Create a lua file akin to this:
```
local sys = {}
sys.requires = { requiredComponents }

function sys.draw(ind)
	-- Add draw code here
end
function sys.update(ind)
	-- Add update code here
end

return sys
```
This is a system and will do nearly everything. These will control components and allow you to--essentially--anything.
In the `requires` table add all components that the system requires; example `sys.requires = {"SpriteRender", "Position"}` (this could be used for a sprite rendering system).


In your main.lua do the following.
1. In love.load add `ecs = require("ecs")`
2. In love.load to add a new system use `ecs.systemLoad(require("filename")`
3. In love.update add `ecs.update(deltaTime)`
4. In love.draw add `ecs.draw()`
5. To add entities use`ecs.entityAdd({ components })` (in the table in the arguments do something like this `{["Sprite"]="sprite.png", ["Position"]={x=10, y=10}}`

Then you can get started making your project!

