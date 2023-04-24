This page describes the vanilla functions of `Board`.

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
    * [GetPawns](#GetPawns)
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
- `void` &nbsp; `Board:AddAnimation(Point, string, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## AddBurst
- `void` &nbsp; `Board:AddBurst(Point, string, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## AddEffect
- `void` &nbsp; `Board:AddEffect(SpaceDamage)`
- `void` &nbsp; `Board:AddEffect(SkillEffect)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## AddPawn
- `Point` &nbsp; `Board:AddPawn(string, string)`
- `Point` &nbsp; `Board:AddPawn(string, Point)`
- `Point` &nbsp; `Board:AddPawn(string)`
- `Point` &nbsp; `Board:AddPawn(Pawn, string)`
- `Point` &nbsp; `Board:AddPawn(Pawn)`
- `Point` &nbsp; `Board:AddPawn(Pawn, Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## AddShield
- `void` &nbsp; `Board:AddShield(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## AddTeleport
- `void` &nbsp; `Board:AddTeleport(Point, Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## AddUniqueBuilding
- `Point` &nbsp; `Board:AddUniqueBuilding(string)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## BlockSpawn
- `void` &nbsp; `Board:BlockSpawn(Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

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

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## ClearSpace
- `void` &nbsp; `Board:ClearSpace(Point)`

_Missing argument list_

&nbsp;
_Missing description_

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
- `int` &nbsp; `Board:GetDistanceToBuilding(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetDistanceToPawn
- `int` &nbsp; `Board:GetDistanceToPawn(Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetEnemyCount
- `int` &nbsp; `Board:GetEnemyCount()`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetHealth
- `int` &nbsp; `Board:GetHealth(Point)`

_Missing argument list_

&nbsp;
_Missing description_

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

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetPath
- `PointList` &nbsp; `Board:GetPath(Point, Point, int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetPawn
- `Pawn` &nbsp; `Board:GetPawn(int)`
- `Pawn` &nbsp; `Board:GetPawn(Point, bool)`
- `Pawn` &nbsp; `Board:GetPawn(Point)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetPawns
- `IntList` &nbsp; `Board:GetPawns(int)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetPawnCount
- `int` &nbsp; `Board:GetPawnCount(int)`
- `int` &nbsp; `Board:GetPawnCount(string)`

_Missing argument list_

&nbsp;
_Missing description_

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
_Missing description_

&nbsp;

## GetRandomBuilding
- `Point` &nbsp; `Board:GetRandomBuilding(bool)`

_Missing argument list_

&nbsp;
_Missing description_

&nbsp;

## GetReachable
- `PointList` &nbsp; `Board:GetReachable(Point, int, int)`

_Missing argument list_

&nbsp;
_Missing description_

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
- `PointList` &nbsp; `Board:GetZone(string)`

"pylons" : Returns the point list of pylons that get deployed in the final battle.

"deployment" : Returns the point list of valid deployment zones based on the layout of the map. Does not account for Items and A.C.I.D. blocking deployment spaces.

"falling" : Returns the point list of points that collapse when the first phase of the final battle is over. Does not account for Mechs standing outside this region, whose tiles collapse as a special hard-coded case.

&nbsp;
_Missing description_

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
| `pawn` | Pawn | The pawn we want to test the damage event on |

&nbsp;
Returns `true` if the specified `spaceDamage` would kill the specified `pawn` if applied to the Board; otherwise `false`.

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
- `bool` &nbsp; `Board:IsVines(Point)`

_Missing argument list_

&nbsp;
_Missing description_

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

_Missing argument list_

&nbsp;
_Missing description_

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
- `void` &nbsp; `Board:SetWeather(int, int, Point, Point, float)`

_Missing argument list_

&nbsp;
_Missing description_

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
- `void` &nbsp; `Board:StartPopEvent(string)`

_Missing argument list_

&nbsp;
_Missing description_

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
