## Table of Contents
* [init.lua](#initlua)


## init.lua

Each mod is defined by its `init.lua` file. This file must exist in `scripts/init.lua` path in your mod's root directory, or mod loader will be unable to load it.
The file, when executed, must return a table with following fields:

| Field | Description |
| --- | --- |
| id | Mod id. A string that is supposed to uniquely identify your mod, and shouldn't change as you release updates to it. |
| name | Name of the mod displayed to the user. |
| description | Description of the mod displayed to the user. Optional. |
| version | A freeform string with mod's version. |
| modApiVersion | Minimum version of the mod loader the mod requires to function. Optional. |
| requirements | A table with mod ids of other mods. This will cause those mods to load before yours.  |
| init | The init function. |
| load | The load function. |


Init function is called by mod loader first, followed by the call to load function.

Arguments for init function are:

| Argument | Description |
| --- | --- |
| self | The mod object. |


Arguments for load function are:

| Argument | Description |
| --- | --- |
| self | The mod object. |
| options | Mod options. Presumably a table. Possiblty not fully implemented yet. |
| version | Mod version *(why is it here?)*. |

The `self` object, passed as first argument to both functions, is the table you previously returned from `init.lua` with following useful fields added:

| Field | Description |
| --- | --- |
| resourcePath | Path to mod's root directory. |
| scriptPath | Path to mod's root script directory - which should be equivalent to `self.resourcePath.."scripts/"`. |
| path | Path to mod's init.lua file. |
| dir | name of the mod's directory inside game's `mods` directory. |

Example:
```lua
local function init(self)
    LOG("Mod is being initialized!")
end

local function load(self,options,version)
    LOG("Mod is being loaded!")
end

return {
	id = "SampleMod",
	name = "Sample mod",
	description = "Description of the sample mod",
	version = "1.0.0",
	modApiVersion = "2.2.5",
	requirements = {},
	init = init,
	load = load,
}
```
