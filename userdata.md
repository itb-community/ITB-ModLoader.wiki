# userdata

This page describes helper functions for `userdata` objects that have been added as part of modding API.

&nbsp;

- [GetUserdataType](#GetUserdataType)
- [modApi.isUserdataClass](#modApiisUserdataClass)
- [modApi.isUserdataInstance](#modApiisUserdataInstance)
- [Game:GetUserdataType](#gamegetuserdatatype)
- [Board:GetUserdataType](#boardgetuserdatatype)
- [Pawn:GetUserdataType](#pawngetuserdatatype)
- [PAWN_FACTORY:GetUserdataType](#pawnfactorygetuserdatatype)
- [Point:GetUserdataType](#pointgetuserdatatype)
- [SkillEffect:GetUserdataType](#skilleffectgetuserdatatype)
- [SpaceDamage:GetUserdataType](#spacedamagegetuserdatatype)

&nbsp;

## `GetUserdataType`
| Argument name | Type | Description |
|---------------|------|-------------|
| `userdata` | userdata | The userdata object we want to query |

returns a string of the userdata type of the specified userdata, or "Unknown", if the userdata does not have a `GetUserdataType` function.

&nbsp;

## `modApi.isUserdataClass`
| Argument name | Type | Description |
|---------------|------|-------------|
| `userdata` | userdata | The userdata object we want to query |

returns `true` if the userdata object is a class, otherwise, `false`.

&nbsp;

## `modApi.isUserdataInstance`
| Argument name | Type | Description |
|---------------|------|-------------|
| `userdata` | userdata | The userdata object we want to query |

returns `true` if the userdata object is an instance of a class, otherwise, `false`.

&nbsp;

## `Game:GetUserdataType`

returns `"Game"`

&nbsp;

## `Board:GetUserdataType`

returns `"Board"`

&nbsp;

## `Pawn:GetUserdataType`

returns `"Pawn"`

&nbsp;

## `PAWN_FACTORY:GetUserdataType`

returns `"PAWN_FACTORY"`

&nbsp;

## `Point:GetUserdataType`

returns `"Point"` if it is a class instance, or `"PointClass"` if it is the Point class itself.

&nbsp;

## `SkillEffect:GetUserdataType`

returns `"SkillEffect"` if it is a class instance, or `"SkillEffectClass"` if it is the SkillEffect class itself.

&nbsp;

## `SpaceDamage:GetUserdataType`

returns `"SpaceDamage"` if it is a class instance, or `"SpaceDamageClass"` if it is the SpaceDamage class itself.

&nbsp;
