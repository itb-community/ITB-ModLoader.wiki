This page describes the vanilla functions of `Board`.

- For a page about the `Board` class functions added by the mod loader, see [Board](https://github.com/itb-community/ITB-ModLoader/wiki/Board).
- For a page about the `Board` class functions added by the memedit, see [Board](https://github.com/itb-community/memedit/wiki/Board).

&nbsp;

# Table of Contents

* [Board](#Board)
    * [AddAlert](#AddAlert)
    * [AddAnimation](#AddAnimation)
    * [AddBurst](#AddBurst)
    * [AddEffect](#AddEffect)
    * [AddPawn](#AddPawn)
    * [AddShield](#AddShield)
    * [AddTeleport](#AddTeleport)
    * [AddUniqueBuilding](#AddUniqueBuilding)
    * [BlockSpawn](#BlockSpawn)
    * [Bounce](#Bounce)
    * [ClearBlockSpawns](#ClearBlockSpawns)
    * [ClearSpace](#ClearSpace)
    * [Crack](#Crack)
    * [DamageSpace](#DamageSpace)
    * [Fade](#Fade)
    * [GetAnotherPlayerPawn](#GetAnotherPlayerPawn)
    * [GetBuildings](#GetBuildings)
    * [GetBuildingCount](#GetBuildingCount)
    * [GetBusyState](#GetBusyState)
    * [GetCustomTile](#GetCustomTile)
    * [GetDeployLocScore](#GetDeployLocScore)
    * [GetDistance](#GetDistance)
    * [GetDistanceToBuilding](#GetDistanceToBuilding)
    * [GetDistanceToPawn](#GetDistanceToPawn)
    * [GetEnemyCount](#GetEnemyCount)
    * [GetHealth](#GetHealth)
    * [GetInfectedCount](#GetInfectedCount)
    * [GetItem](#GetItem)
    * [GetMechDamage](#GetMechDamage)
    * [GetPath](#GetPath)
    * [GetPawn](#GetPawn)
    * [GetPawns](#GetPawns)
    * [GetPawnCount](#GetPawnCount)
    * [GetPawnSpace](#GetPawnSpace)
    * [GetPawnTeam](#GetPawnTeam)
    * [GetRandomBuilding](#GetRandomBuilding)
    * [GetReachable](#GetReachable)
    * [GetSimplePath](#GetSimplePath)
    * [GetSimpleReachable](#GetSimpleReachable)
    * [GetSize](#GetSize)
    * [GetTerrain](#GetTerrain)
    * [GetTurn](#GetTurn)
    * [GetZone](#GetZone)
    * [IsAcid](#IsAcid)
    * [IsBlocked](#IsBlocked)
    * [IsBuilding](#IsBuilding)
    * [IsBusy](#IsBusy)
    * [IsCrackable](#IsCrackable)
    * [IsCracked](#IsCracked)
    * [IsDamaged](#IsDamaged)
    * [IsDangerous](#IsDangerous)
    * [IsDangerousItem](#IsDangerousItem)
    * [IsDeadly](#IsDeadly)
    * [IsEdge](#IsEdge)
    * [IsEnvironmentDanger](#IsEnvironmentDanger)
    * [IsFire](#IsFire)
    * [IsFrozen](#IsFrozen)
    * [IsItem](#IsItem)
    * [IsPawnAlive](#IsPawnAlive)
    * [IsPawnSpace](#IsPawnSpace)
    * [IsPawnTeam](#IsPawnTeam)
    * [IsPod](#IsPod)
    * [IsPowered](#IsPowered)
    * [IsSafe](#IsSafe)
    * [IsSmoke](#IsSmoke)
    * [IsSpawning](#IsSpawning)
    * [IsTargeted](#IsTargeted)
    * [IsTerrain](#IsTerrain)
    * [IsUniqueBuilding](#IsUniqueBuilding)
    * [IsValid](#IsValid)
    * [IsVines](#IsVines)
    * [IsWall](#IsWall)
    * [LockBomb](#LockBomb)
    * [MarkFlashing](#MarkFlashing)
    * [MarkSpaceColor](#MarkSpaceColor)
    * [MarkSpaceDamage](#MarkSpaceDamage)
    * [MarkSpaceDesc](#MarkSpaceDesc)
    * [MarkSpaceImage](#MarkSpaceImage)
    * [MarkSpaceSimpleColor](#MarkSpaceSimpleColor)
    * [Ping](#Ping)
    * [RandomizeTerrain](#RandomizeTerrain)
    * [RemovePawn](#RemovePawn)
    * [RemoveShield](#RemoveShield)
    * [SetAcid](#SetAcid)
    * [SetCustomTile](#SetCustomTile)
    * [SetDangerous](#SetDangerous)
    * [SetFrozen](#SetFrozen)
    * [SetHealth](#SetHealth)
    * [SetItem](#SetItem)
    * [SetLava](#SetLava)
    * [SetPopulated](#SetPopulated)
    * [SetSmoke](#SetSmoke)
    * [SetTerrain](#SetTerrain)
    * [SetTerrainIcon](#SetTerrainIcon)
    * [SetWall](#SetWall)
    * [SetWeather](#SetWeather)
    * [Slide](#Slide)
    * [SpawnPawn](#SpawnPawn)
    * [SpawnQueued](#SpawnQueued)
    * [StartMechTravel](#StartMechTravel)
    * [StartPopEvent](#StartPopEvent)
    * [StartShake](#StartShake)
    * [StopWeather](#StopWeather)

&nbsp;

# Board

&nbsp;

## AddAlert
- `void` &nbsp; `Board:AddAlert(tile, alert)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to add the alert on |
| `alert` | string | The text to display |

&nbsp;
Displays text at the chosen tile.

&nbsp;

## AddAnimation
- `void` &nbsp; `Board:AddAnimation(location, animationId, delayIndex)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `location` | Point | The board tile we want to add the animation to |
| `animationId` | string | The id of the animation we want to add |
| `delayIndex` | number | An index specifying the direction of the animation, and whether it makes the board busy |

&nbsp;
Adds an animation to the board at the specified location. The animation id is the name of the animation in the table `ANIMS`, which holds all animations.

Delay index:
| Index | Global name | Direction | Busy Board |
|-------|-------------|-----------|-------------|
| 1 | ANIM_NO_DELAY | forward | no |
| 2 | ANIM_DELAY | forward | yes |
| 4 | ANIM_REVERSE | reverse | no |
| 6 | - | reverse | yes |

&nbsp;

## AddBurst
- `void` &nbsp; `Board:AddBurst(Point, emitterID, direction)`

_Missing argument list_

&nbsp;
Adds an emitter at the specified position on the board. Vanilla always uses DIR_NONE as the final argument.

&nbsp;

## AddEffect
- `void` &nbsp; `Board:AddEffect(SpaceDamage)`
- `void` &nbsp; `Board:AddEffect(SkillEffect)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `spaceDamage` | SpaceDamage | The SpaceDamage object we want to apply to the board |
| `skillEffect` | SkillEffect | The SkillEffect object we want to apply to the board |

&nbsp;
Applies a SkillEffect object to the board, which is essentially a list of SpaceDamage objects carried out in sequence; or applies a single SpaceDamage object to the board.

&nbsp;

## AddPawn
- `Point` &nbsp; `Board:AddPawn(pawnType, zone)`
- `Point` &nbsp; `Board:AddPawn(pawnType, location)`
- `Point` &nbsp; `Board:AddPawn(pawnType)`
- `Point` &nbsp; `Board:AddPawn(pawn, zone)`
- `Point` &nbsp; `Board:AddPawn(pawn, location)`
- `Point` &nbsp; `Board:AddPawn(pawn)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `pawnType` | string | The name of the pawn we want to add |
| `pawn` | BoardPawn | The BoardPawn object we want to add to the board |
| `location` | Point | The zone we want to add the pawn to |
| `zone` | string | The zone we want to add the pawn to |

&nbsp;
Adds a unit to the board, with several possible signatures. The first argument specified what to place. The second argument, if any, specified where to place it.
- If a `pawnType` is specified, a unit with this type will be created and placed according to the second argument
- If a `pawn` object is specified, this unit will be placed according the second argument
- If a `location` is given, the unit will be placed there
- If a `zone` is given, the unit will be placed on one of the remaining available tiles in that zone. Otherwise it will not be placed
- If there is no second argument, the unit will be placed on a random location

&nbsp;

## AddShield
- `void` &nbsp; `Board:AddShield(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The board tile we want to add the shield to |

&nbsp;
Adds a shield to Mountains, Buildings or the unit occupying the specified tile.

&nbsp;

## AddTeleport
- `void` &nbsp; `Board:AddTeleport(tileA, tileB)`


| Argument name | Type | Description |
|---------------|------|-------------|
| `tileA` | Point | The board tile of the first end of the teleporter |
| `tileB` | Point | The board tile of the other end of the teleporter |

&nbsp;
Adds two teleporter pads that teleport between each other. The first call to this function creates red teleporter pads. The second, and every subsequent call adds blue teleporter pads. It is possible to remove teleporter pad graphics by changing the terrain; but there are currently no known ways to remove their effect once they have been placed.

&nbsp;

## AddUniqueBuilding
- `Point` &nbsp; `Board:AddUniqueBuilding(buildingType)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `buildingType` | string | The type of the unique building |

&nbsp;
Changes a random building into a unique building of the specified type, and returns the tile that was changed.

&nbsp;

## BlockSpawn
- `void` &nbsp; `Board:BlockSpawn(location, blockDurationIndex)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `location` | Point | The location of the board tile we want to block |
| `blockDurationIndex` | number | An index specifying how long the spawn block will last |

&nbsp;
Block units that have random spawning locations from spawning on the specific tile. Does not block spawning units if their spawn location is specified with tile or zone.

Block duration index:
| Index | Global name | Duration |
|-------|-------------|----------|
| 1 | BLOCK_TEMP | 1 turn |
| 2 | BLOCK_PERM | Until mission end |


&nbsp;

## Bounce
- `int` &nbsp; `Board:Bounce(tile, height)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to bounce |
| `height` | int | The amount of bounciness |

&nbsp;
Visually moves a tile up or down, then returns it to its original position. Positive values move it down, negative values move it up. A value of 0 makes the tile invisible until the board graphics are updated (unsure this is the correct term, it reappears on turn reset), even if damaged.
&nbsp;

## ClearBlockSpawns
- `void` &nbsp; `Board:ClearBlockSpawns()`

&nbsp;
Clears blocked spawns set by [BlockSpawn](blockspawn).

&nbsp;

## ClearSpace
- `void` &nbsp; `Board:ClearSpace(location)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `location` | Point | The location we want to clear |

&nbsp;
Clears the specified tile on the board for most things. Removing any units on it, and changing it to TERRAIN_ROAD.

**Note:** There are certain features that will not be removed by this function.

&nbsp;

## Crack
- `void` &nbsp; `Board:Crack(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## DamageSpace
- `void` &nbsp; `Board:DamageSpace(Point, int)`
- `void` &nbsp; `Board:DamageSpace(SpaceDamage)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## Fade
- `void` &nbsp; `Board:Fade(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetAnotherPlayerPawn
- `int` &nbsp; `Board:GetAnotherPlayerPawn(int, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetBuildings
- `PointList` &nbsp; `Board:GetBuildings()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetBuildingCount
- `int` &nbsp; `Board:GetBuildingCount(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetBusyState
- `int` &nbsp; `Board:GetBusyState()`

&nbsp;
Returns an integer larger than 0 if the board is busy, or 0 if the board is busy. The return value indicates what the Board is busy doing.

&nbsp;

## GetCustomTile
- `string` &nbsp; `Board:GetCustomTile(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetDeployLocScore
- `number` &nbsp; `Board:GetDeployLocScore(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Unknown.

&nbsp;

## GetDistance
- `int` &nbsp; `Board:GetDistance(Point, Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetDistanceToBuilding
- `int` &nbsp; `Board:GetDistanceToBuilding(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns the distance from `tile` to the closest building. Returns 0 if `tile` contains a buillding.

&nbsp;

## GetDistanceToPawn
- `int` &nbsp; `Board:GetDistanceToPawn(tile, team)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `team` | int | The constant representing the team of the pawn |

&nbsp;
Returns the closest pawn to `tile` that belongs to `team`. Returns 0 if a pawn of `team` is on `tile`. `team` takes values like `TEAM_ENEMY`, `TEAM_PLAYER`, or `TEAM_ANY`.

&nbsp;

## GetEnemyCount
- `int` &nbsp; `Board:GetEnemyCount()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetHealth
- `int` &nbsp; `Board:GetHealth(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |


&nbsp;
Returns the health of a board tile; intact mountains return 2, damaged mountains return 1, buildings return however many buildings are still standing on that tile. Returns strange results for ground tiles.

&nbsp;

## GetInfectedCount
- `int` &nbsp; `Board:GetInfectedCount()`

&nbsp;
Unknown.

&nbsp;

## GetItem
- `string` &nbsp; `Board:GetItem(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns the string of the item definition that is on the specified `tile`, or a blank string if there is none.

&nbsp;

## GetMechDamage
- `int` &nbsp; `Board:GetMechDamage()`

Returns the total amount of damage currently taken by mechs. This is used in the "finish battle with less than 4 Mech Damage" objective.

&nbsp;

## GetPath
- `PointList` &nbsp; `Board:GetPath(start, end, pathProfile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `start` | Point | The board tile we want to start from |
| `end` | Point | The board tile we want to end at |
| `pathProfile` | int | The path profile governing movement |

&nbsp;
Returns a `PointList` consisting of the path a pawn with `pathProfile` would use to move from `start` to `end`.
For a pawn with 4 movement, it would contain up to 5 points, starting with `start` and ending with `end`.

&nbsp;

## GetPawn
- `Pawn` &nbsp; `Board:GetPawn(id)`
- `Pawn` &nbsp; `Board:GetPawn(tile, flag)`
- `Pawn` &nbsp; `Board:GetPawn(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `id` | int | The id of a pawn|
| `flag` | boolean | unknown|

&nbsp;
Returns a pawn, either from its ID or from its location. Extremely useful. Can be used to check whether a tile contains a pawn, to iterate over mechs (mechs always have IDs 0, 1, and 2), and a lot more.

&nbsp;

## GetPawns
- `IntList` &nbsp; `Board:GetPawns(team)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `team` | int | The team whose pawns you want |

&nbsp;
Returns a list containing the IDs of all pawns on the board in `team`. You can also use `TEAM_ANY` as the value for `team` to get all pawns.

&nbsp;

## GetPawnCount
- `int` &nbsp; `Board:GetPawnCount(int)`
- `int` &nbsp; `Board:GetPawnCount(string)`


| Argument name | Type | Description |
|---------------|------|-------------|
| `team` | int | The team whose pawns you want to count |

&nbsp;
Returns the number of pawns belonging to team. The string version is unused in vanilla and its purpose is unknown.

&nbsp;

## GetPawnSpace
- `Point` &nbsp; `Board:GetPawnSpace(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetPawnTeam
- `int` &nbsp; `Board:GetPawnTeam(int, int)`
- `int` &nbsp; `Board:GetPawnTeam(Point)`

_Missing argument list_

&nbsp;
Returns the team of the pawn on a tile.

&nbsp;

## GetRandomBuilding
- `Point` &nbsp; `Board:GetRandomBuilding(bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetReachable
- `PointList` &nbsp; `Board:GetReachable(originTile, distance, pathProfile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `originTile` | Point | The board tile we want to start from |
| `distance` | int | The max distance from originTile |
| `pathProfile` | int | The path profile governing movement |

&nbsp;
Returns the list of all points a pawn with `pathProfile` in `originTile` can move to within a distance of `distance` or less.

&nbsp;

## GetSimplePath
- `PointList` &nbsp; `Board:GetSimplePath(originTile, destinationTile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `originTile` | Point | The board tile we want to start from |
| `destinationTile` | string | The board tile we want to end up at |

&nbsp;
Returns a PointList of Points between `originTile` and `destinationTile`. If a simple path cannot be found, and empty PointList will be returned. _(needs more investigation regarding what constitutes a simple path)_

&nbsp;

## GetSimpleReachable
- `PointList` &nbsp; `Board:GetSimpleReachable(originTile, distance, flag)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `distance` | int | The distance from the original tile we want to travel |
| `flag` | boolean | unknown - something with diagonals |

&nbsp;
Returns a PointList of Points. _(needs more investigation)_

&nbsp;

## GetSize
- `Point` &nbsp; `Board:GetSize()`

&nbsp;
Returns a Point with x and y equal the size of the Board.

&nbsp;

## GetTerrain
- `int` &nbsp; `Board:GetTerrain(int, int)`
- `int` &nbsp; `Board:GetTerrain(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetTurn
- `int` &nbsp; `Board:GetTurn()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetZone
- `PointList` &nbsp; `Board:GetZone(zone)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `zone` | string | The name of the zone we want to retrieve the PointList for |

&nbsp;

Some maps have special "zones" defined in the map file. These "zones" are a list of `Point`s on the board, and are usually used by the missions to place units, or interact with certain tiles in some way.

Some examples of deployment zones used in vanilla maps. Modded maps could have additional zones defined.
| Zone | Description |
|------|-------------|
| acid | unknown |
| barrels | Barrel locations |
| belt | Belt locations |
| deployment | Custom deployment zone used in some maps. Most maps use the default 3x6 deployment zone minus invalid deployment tiles |
| disposal | Disposal Unit locations |
| enemy | Enemy deployment zone |
| falling | Falling tiles when the first phase of the final battle is over. Does not account for Mechs standing outside this region, whose tiles collapse as a special hard-coded case |
| filler | Earth Mover locations |
| lasers | Laser locations |
| pistons | Piston locations |
| pylons | Pylon locations in the final battle |
| return | seems to be used in some unused capture the flag maps |
| satellite | Satellite Rockets locations |

&nbsp;

## IsAcid
- `bool` &nbsp; `Board:IsAcid(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsBlocked
- `boolean` &nbsp; `Board:IsBlocked(tile, pathing)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `pathing` | int | The pathing type we want to check |

&nbsp;
Returns `true` if the `tile` is blocked for the specified `pathing` type; otherwise `false`.

&nbsp;

## IsBuilding
- `bool` &nbsp; `Board:IsBuilding(int, int)`
- `bool` &nbsp; `Board:IsBuilding(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsBusy
- `boolean` &nbsp; `Board:IsBusy()`

&nbsp;
Returns `true` if the Board is busy doing something; otherwise `false`.

&nbsp;

## IsCrackable
- `boolean` &nbsp; `Board:IsCrackable(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if the tile is crackable; otherwise `false`. **NOTE:** This function was not available last I checked, but maybe it is available in a newer version of the game.

&nbsp;

## IsCracked
- `boolean` &nbsp; `Board:IsCracked(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if the tile is cracked; otherwise `false`.

&nbsp;

## IsDamaged
- `bool` &nbsp; `Board:IsDamaged(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsDangerous
- `boolean` &nbsp; `Board:IsDangerous(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if the specified `tile` is marked as dangerous with [SetDangerous](#SetDangerous); otherwise `false`.

&nbsp;

## IsDangerousItem
- `boolean` &nbsp; `Board:IsDangerousItem(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if there is a dangerous item on the specified `tile`; otherwise `false`. A dangerous item is an item that deals damage. _(needs verification)_

&nbsp;

## IsDeadly
- `boolean` &nbsp; `Board:IsDeadly(spaceDamage, pawn)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `spaceDamage` | SpaceDamage | The damage event we want to test on a target pawn |
| `pawn` | Pawn | The attacking pawn |

&nbsp;
Returns `true` if the specified `spaceDamage` would kill the pawn on that space taking into account any modifiers on the specified `pawn` (e.g. boost); otherwise `false`.

&nbsp;

## IsEdge
- `bool` &nbsp; `Board:IsEdge(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Checks whether a given tile is on the edge of the board(x = 1 or x = 8 or y = 1 or y = 8). Used for vanilla position score: Veks on the edge are hard to push, so they are discouraged from moving to an edge.

&nbsp;

## IsEnvironmentDanger
- `boolean` &nbsp; `Board:IsEnvironmentDanger(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if there is an environement danger on the specified `tile`; otherwise `false`. Unknown what consitutes environment danger.

&nbsp;

## IsFire
- `bool` &nbsp; `Board:IsFire(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsFrozen
- `bool` &nbsp; `Board:IsFrozen(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsItem
- `boolean` &nbsp; `Board:IsItem(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if there is an item on the specified `tile`; otherwise `false`.

&nbsp;

## IsPawnAlive
- `bool` &nbsp; `Board:IsPawnAlive(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsPawnSpace
- `boolean` &nbsp; `Board:IsPawnSpace(tile)`
- `boolean` &nbsp; `Board:IsPawnSpace(tile, flag)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `flag` | boolean | unknown |

&nbsp;
Returns `true` if there is a pawn on the specified `tile`; otherwise `false`. _Unknown what the flag does._

&nbsp;

## IsPawnTeam
- `bool` &nbsp; `Board:IsPawnTeam(int, int, int)`
- `bool` &nbsp; `Board:IsPawnTeam(Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsPod
- `boolean` &nbsp; `Board:IsPod(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Returns `true` if there is a pod on the specified `tile`; otherwise `false`.

&nbsp;

## IsPowered
- `bool` &nbsp; `Board:IsPowered(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsSafe
- `bool` &nbsp; `Board:IsSafe(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsSmoke
- `bool` &nbsp; `Board:IsSmoke(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsSpawning
- `bool` &nbsp; `Board:IsSpawning(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsTargeted
- `bool` &nbsp; `Board:IsTargeted(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsTerrain
- `bool` &nbsp; `Board:IsTerrain(Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsUniqueBuilding
- `bool` &nbsp; `Board:IsUniqueBuilding(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## IsValid
- `boolean` &nbsp; `Board:IsValid(tile)`
- `boolean` &nbsp; `Board:IsValid(x, y)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `x` | int | X coordinate of the board tile we want to check |
| `y` | int | Y coordinate of the board tile we want to check |

&nbsp;
Returns `true` if the specified `tile` is on the Board; otherwise `false`.

&nbsp;

## IsVines
- `bool` &nbsp; `Board:IsVines(tile)`


| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Used for a scrapped enemy that spread "vines" on the battlefield. The corresponding SpaceDamage field does nothing when applied; this function likely does nothing.

&nbsp;

## IsWall
- `bool` &nbsp; `Board:IsWall(Point, int, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## LockBomb
- `void` &nbsp; `Board:LockBomb()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## MarkFlashing
- `void` &nbsp; `Board:MarkFlashing(Point, bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## MarkSpaceColor
- `void` &nbsp; `Board:MarkSpaceColor(Point, GL_Color)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## MarkSpaceDamage
- `void` &nbsp; `Board:MarkSpaceDamage(SpaceDamage)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## MarkSpaceDesc
- `void` &nbsp; `Board:MarkSpaceDesc(Point, string, bool)`
- `void` &nbsp; `Board:MarkSpaceDesc(Point, string)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## MarkSpaceImage
- `void` &nbsp; `Board:MarkSpaceImage(Point, string, GL_Color)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## MarkSpaceSimpleColor
- `void` &nbsp; `Board:MarkSpaceSimpleColor(Point, GL_Color)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## Ping
- `void` &nbsp; `Board:Ping(Point, GL_Color)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## RandomizeTerrain
- `void` &nbsp; `Board:RandomizeTerrain(int, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## RemovePawn
- `void` &nbsp; `Board:RemovePawn(Pawn)`
- `void` &nbsp; `Board:RemovePawn(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## RemoveShield
- `int` &nbsp; `Board:RemoveShield(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetAcid
- `void` &nbsp; `Board:SetAcid(Point, bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetCustomTile
- `void` &nbsp; `Board:SetCustomTile(Point, string)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetDangerous
- `boolean` &nbsp; `Board:SetDangerous(tile)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |

&nbsp;
Marks the specified `tile` as dangerous. This will make the function [IsDangerous](#IsDangerous) return `true` for this `tile` until the start of the next enemy turn. A tile that is marked as dangerous affects Vek AI _(needs verification for whether it is any next turn or the next enemy turn, and how this affects Vek AI)_

&nbsp;

## SetFrozen
- `void` &nbsp; `Board:SetFrozen(Point, bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetHealth
- `void` &nbsp; `Board:SetHealth(Point, int, int)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to set health |
| `health_curr` | int | The amount of buildings standing |
| `health_max` | int | The total amount of buildings (standing and destroyed) |

&nbsp;
Change the amount of buildings on a tile: `health_curr` is the amount of standing buildings and `health_max` is the total amount of buildings. (so the amount of destroyed building is the difference between them)
Only works on tiles with buildings (it doesn't work on buildings' rubbles either).
This doesn't affect the Power Grid.

&nbsp;

## SetItem
- `void` &nbsp; `Board:SetItem(tile, itemType)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `tile` | Point | The location of the board tile we want to check |
| `itemType` | string | The item definition of the item we want to create |

&nbsp;
Creates an item of the specified `itemType` on the specified `tile`.

&nbsp;

## SetLava
- `void` &nbsp; `Board:SetLava(Point, bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetPopulated
- `void` &nbsp; `Board:SetPopulated(bool, Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetSmoke
- `void` &nbsp; `Board:SetSmoke(Point, bool, bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetTerrain
- `void` &nbsp; `Board:SetTerrain(Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetTerrainIcon
- `void` &nbsp; `Board:SetTerrainIcon(Point, string)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetWall
- `void` &nbsp; `Board:SetWall(bool, Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SetWeather
- `void` &nbsp; `Board:SetWeather(intensity, weather, startLoc, endLoc, duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `intensity` | int | The intensity of the weather |
| `weather` | int | The kind of weather |
| `startLoc` | Point | The first point affected |
| `endLoc` | Point | The last point affected |
| `duration` | int | The duration in seconds |

&nbsp;
Sets the weather over a part of the board.
`intensity` determines the amount of rain drops/snowflakes falling, visually speaking.
`weather` determines the kind of visual effect playing. It can be either RAIN_NORMAL, RAIN_ACID, or RAIN_SNOW.
`startLoc` determines the first tile affected.
`endLoc` determines the last tile affected.
`duration` determines the duration of the weather in seconds.
Note that only one weather may be active at once; even if they don't overlap, creating a second weather will cancel the first.

&nbsp;

## Slide
- `void` &nbsp; `Board:Slide(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SpawnPawn
- `int` &nbsp; `Board:SpawnPawn(string)`
- `int` &nbsp; `Board:SpawnPawn(string, string)`
- `int` &nbsp; `Board:SpawnPawn(string, Point)`
- `void` &nbsp; `Board:SpawnPawn(Pawn)`
- `void` &nbsp; `Board:SpawnPawn(Pawn, string)`
- `void` &nbsp; `Board:SpawnPawn(Pawn, Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## SpawnQueued
- `void` &nbsp; `Board:SpawnQueued()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## StartMechTravel
- `void` &nbsp; `Board:StartMechTravel()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## StartPopEvent
- `void` &nbsp; `Board:StartPopEvent(message)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `message` | string | The message to display |

&nbsp;
Displays a message from a populated building. The possible values for `message` are:
Opening, Closing, Closing_Dead, Closing_Perfect, Closing_Bad, Threatened, Killed, Shielded, Frozen, Wind_Triggered, Smoked.

&nbsp;

## StartShake
- `void` &nbsp; `Board:StartShake(duration)`

| Argument name | Type | Description |
|---------------|------|-------------|
| `duration` | float | The duration, in seconds, for which to shake the board|

&nbsp;
Visually shakes the board for a given duration.

&nbsp;

## StopWeather
- `void` &nbsp; `Board:StopWeather()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;
