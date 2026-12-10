The Game object contains various functions returning or altering data about the current run. Note that these cannot work in the hangar, before a run starts. Weapons using these functions must guard against Game being nil or against the Board being a TipImage.

`Game:ModifyPowerGrid(amount)`
Adds `amount` to the current grid level. Negative values decrease remaining grid power.

`Game:GetPower()`
Returns the current grid power.

`Game:GetTeamTurn()`
Returns either TEAM_PLAYER or TEAM_ENEMY, depending on whose turn it is.

`Game:GetTurnCount()`
Returns the number of turns that have elapsed in the current mission. Often used in conjunction with GetCurrentMission().TurnLimit.

`Game:IsMechClass(weaponId)`
Returns whether the weapon with the given ID is equippable by mechs (ie. not TechnoVek or Enemy).

`Game:TriggerSound(soundPath)`
Plays a sound.

`Game:GetEventCount(eventId)`
Returns the number of times a given event happened in the current mission. Valid event IDs are:
- EVENT_MOUNTAIN_DESTROYED
- EVENT_ENEMY_KILLED
- EVENT_SPAWNBLOCKED
- EVENT_REPAIR_PICKUP
- EVENT_REPAIR_UNDO
- EVENT_ACID_DESTROYED

`Game:BlockNextTurn()`
Used in the tutorial mission. Seems to do nothing.

`Game:GetCorp()`
Returns the table for the corporation corresponding to the current island. You can use Game:GetCorp().name to get its name, for instance.

`Game:GetPawn(id)`
Returns the mech with the given ID. Works outside of missions.

`Game:GetSector()`
Returns the number of the current island. Starts at 1. Going into the final island with 2 islands completed would make GetSector() return 3.

`Game:AddWeapon(weapon)`
Adds the weapon with the given ID to the player's inventory.

`Game:GetSquad()`
Returns the name of the squad the player is using.

`Game:GetItems()`
Returns a string that can be split into a table of all weapons and pilots, both in storage and mechs.
The order is:
- all items in storage
- first mech's weapon 1, weapon 2, then pilot
- second mech's weapon 1, weapon 2, then pilot
- third mech's weapon 1, weapon 2, then pilot
Empty items and AI pilots are ignored.

`Game:RemoveItem(string)`
Removes all instances of the pilot or weapon whose ID is the specified string.