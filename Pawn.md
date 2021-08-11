# Pawn

This page describes functions of `Pawn` that have been added or changed as part of modding API.

For a page about the `Pawn` class as defined in vanilla version of the game, see [[[Vanilla] Pawn]]

&nbsp;

- [Board Pawn](#board-pawn):
  - [ApplyDamage](#applyDamage)
  - [ClearUndoMove](#clearundomove)
  - [GetAbility](#getability)
  - [GetMutation](#getmutation)
  - [GetPilotSkill](#getpilotskill)
  - [GetQueued](#getqueued)
  - [IsArmor](#isarmor)
  - [IsHighlighted](#isHighlighted)
  - [IsIgnoreFire](#isIgnoreFire)
  - [IsIgnoreSmoke](#isIgnoreSmoke)
  - [IsIgnoreWeb](#isIgnoreWeb)
  - [IsMutation](#ismutation)
  - [IsNeutral](#isneutral)
  - [IsPilotSkill](#ispilotskill)
  - [IsPowered](#ispowered)
  - [IsQueued](#isqueued)
  - [SetFire](#setFire)
  - [SetNeutral](#setneutral)
  - [SetPowered](#setpowered)
- [Pawn Type](#pawn-class)
  - [MoveSkill](#moveskill)

&nbsp;

# Board Pawn

These functions are relevant to a pawn instance within the game, such as the one returned by `Board:GetPawn`.

&nbsp;

## `ApplyDamage`

Signature: `void ApplyDamage(SpaceDamage)`

Applies a `SpaceDamage` event directly to the pawn, without affecting the Board. This function uses [`SkillEffect:AddSafeDamage`](//github.com/kartoFlane/ITB-ModLoader/wiki/SkillEffect#addsafedamage) under the hood.

&nbsp;

## `ClearUndoMove`

Signature: `void ClearUndoMove()`

Clear's the pawn's undoable flag, so that its most recent move cannot be undone by the player. Useful to prevent undo abuse with some modded weapons / move skills.

Example:
```lua
local pawn = Game:GetPawn(1) -- grab some pawn userdata reference
pawn:ClearUndoMove()
```

&nbsp;

## `GetAbility`

Signature: `string GetAbility()`

Returns the pilot skill of the pawn's pilot, or an empty string if the pawn has no pilot or the pilot has no pilot skill.

&nbsp;

## `GetMutation`

Signature: `int GetMutation()`

Returns the current mutation (Psion buff) of the pawn, or `nil` if it has none. See: `SetMutation` for more info about mutations.
Returns `nil` if called while not in a mission.

&nbsp;

## `GetPilotSkill`

Signature: `string GetPilotSkill()`

This function is the same as [Pawn.GetAbility](#getability).

&nbsp;

## `GetQueued`

Signature: `table GetQueued()`

Returns a `table` of data containing information about the pawn's current queued attack.
Returns `nil` if the pawn has not queued an attack.
Returns `nil` if called while not in a mission.

Returned table:

| Table field | Type | Description |
|---|---|---|
| piOrigin | Point | Origin of pawn |
| piTarget | Point | Unknown. More testing needed |
| piQueuedShot | Point | Target tile of attack |
| iQueuedSkill | string | id of Skill being queued |

&nbsp;

## `IsArmor`

Signature: `boolean IsArmor()`

Returns `true` if a pawn has armor. `false` otherwise.

&nbsp;

## `IsHighlighted`

Signature: `boolean IsHighlighted()`

Returns `true` if the pawn is highlighted, otherwise `false`.
Returns `nil` if called while not in a mission.

&nbsp;

## `IsIgnoreFire`

Signature: `boolean IsIgnoreFire()`

Returns `true` if the pawn is immune to fire, otherwise `false`.

&nbsp;

## `IsIgnoreSmoke`

Signature: `boolean IsIgnoreSmoke()`

Returns `true` if the pawn ignores smoke, otherwise `false`.

&nbsp;

## `IsIgnoreWeb`

Signature: `boolean IsIgnoreWeb()`

Returns `true` if the pawn is immune to being webbed, otherwise `false`.

&nbsp;

## `IsMutation`

Signature: `boolean IsMutation(int)`

Returns `true` if a pawn has the specific mutation (Psion buff). `false` otherwise. See: `SetMutation` for more info about mutations.
Returns `nil` if called while not in a mission.

&nbsp;

## `IsNeutral`

Signature: `boolean IsNeutral()`

Returns `true` if the pawn is neutral. `false` otherwise.
Returns `nil` if called while not in a mission.

&nbsp;

## `IsPilotSkill`

Signature: `boolean IsPilotSkill(string)`

Returns `true` if the pawn has a pilot with the specified pilot skill. `false` otherwise.

This function is the same as `Pawn.IsAbility`.

&nbsp;

## `IsPowered`

Signature: `boolean IsPowered()`

Returns `true` if the pawn is powered and able to act. `false` otherwise.
Returns `nil` if called while not in a mission.

&nbsp;

## `IsQueued`

Signature: `boolean IsQueued()`

Returns `true` if a pawn has queued up an attack. `false` otherwise.

&nbsp;

## `SetFire`

Signature: `void SetFire(boolean)`

Setting this to `true` applies fire to the pawn. Setting to `false` removes it.

&nbsp;

## `SetNeutral`

Signature: `void SetNeutral(boolean)`

Behaves the same way as vanilla `SetNeutral`, except saves the game immediately if the operation succeeds.

&nbsp;

## `SetPowered`

Signature: `void SetPowered(boolean)`

Behaves the same way as vanilla `SetPowered`, except saves the game immediately if the operation succeeds.

# Pawn Type

These functions and fields are relevant to a pawn type class created on initialization, such as the mech pawn classes.

&nbsp;

## `MoveSkill`

Field containing a move `Skill` object to use for this pawn. Whenever the pawn moves, this skill will be called instead of the default logic.

The skill can contain a `GetTargetArea` and a `GetSkillEffect` function, which will be called at the relevant times. Note that due to a modding limitation, `GetTargetArea` is not called on hovering over the pawn, but will be properly called once the pawn is selected.