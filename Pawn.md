# Pawn

This page describes functions of `Pawn` that have been added or changed as part of modding API.

For a page about the `Pawn` class as defined in vanilla version of the game, see [[[Vanilla] Pawn]]

&nbsp;

List of functions:
- [SetNeutral](#setneutral)
- [IsNeutral](#isneutral)
- [SetPowered](#setpowered)
- [IsPowered](#ispowered)
- [GetMutation](#getmutation)
- [IsMutation](#ismutation)
- [IsArmor](#isarmor)
- [GetQueued](#getqueued)
- [IsQueued](#isqueued)

&nbsp;

# Functions

&nbsp;

## `SetNeutral`

Signature: `void SetNeutral(boolean)`

Behaves the same way as vanilla `SetNeutral`, except saves the game immediately if the operation succeeds.

&nbsp;

## `IsNeutral`

Signature: `boolean IsNeutral()`

Returns `true` if the pawn is neutral. `false` otherwise.
Returns `nil` if called while not in a mission.

&nbsp;

## `SetPowered`

Signature: `void SetPowered(boolean)`

Behaves the same way as vanilla `SetPowered`, except saves the game immediately if the operation succeeds.

&nbsp;

## `IsPowered`

Signature: `boolean IsPowered()`

Returns `true` if the pawn is powered and able to act. `false` otherwise.
Returns `nil` if called while not in a mission.