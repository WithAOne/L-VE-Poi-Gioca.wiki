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

This is a system and will do everything. These will control components and allow you to--essentially--anything.
In the `requires` table add all components that the system requires; example `sys.requires = {"SpriteRender", "Position"}` (this could be used for a sprite rendering system).


In your main.lua do the following.
1. In love.load add `ecs = require("ecs")`
2. In love.load add `ecs.systemNew(filename)`
3. In love.update add `ecs.update(deltaTime)`
4. In love.draw add `ecs.draw()`
5. To add entities add `ecs.entityAdd({ components })`
6. To add systems add `ecs.systemAdd(require("filename"))`

