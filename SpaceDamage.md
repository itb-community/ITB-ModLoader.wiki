# Table of Contents

* [ListFields](#listfields)
* [Clone](#clone)
* [ToTable](#totable)
* [IsMetadata](#ismetadata)

&nbsp;

# SpaceDamage

&nbsp;

## `ListFields`

Lists all fields a `SpaceDamage` can hold. Useful for iterating.

&nbsp;

## `Clone`

Copies this `SpaceDamage` instance and returns a new one, that holds the exact same data.

&nbsp;

## `ToTable`

Converts this `SpaceDamage` to a table.

&nbsp;

## `IsMetadata`

Returns `true` if this `SpaceDamage` instance is a metadata instance added by the mod loader.  
Metadata instances hold additional information about the `SpaceDamage` instance that comes after them in the `DamageList`.

For details, see [SkillEffect:GetMetadata](//github.com/kartoFlane/ITB-ModLoader/wiki/SkillEffect#getmetadata)

