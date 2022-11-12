This page documents features that are not accessible to modders as of Into the Breach version 1.2.86. They are documented here in the hopes that Subset Games might be able to make some of these features accessible to modders in future patches.

## General

* Add an empty `modloader.lua` script to the end of the scripts loaded in `scripts.lua`, that way we can override an empty file instead of having to modify the large `scripts.lua` file.
* Hopefully trivial: Make palettes at indexes beyond 14 always unlocked instead of always locked
* Ability to set boosted status on a unit, e.g. `Pawn:SetBoosted()`. Would be great if that included skill effect `iBoosted`, but a simple `Pawn:SetBoosted(bool)` would be sufficient. Boost can still clear after attacking, and would not expect this function to override pilot/psion abilities unless its easier to do so.

## Helpers

* Functions similar to `IsTestMechScenario` to identify where we are in the ITB UIs. For instance,
    * A function to check if we are on the main menu
    * A function to check if we are in the hangar
    
* PILOT_FACTORY and WEAPON_FACTORY similar to PAWN_FACTORY, able to create userdata objects of pilots and weapons.

* BoardPawn functions capable of
    * get/set/rem pilot at any time, using userdata pilot objects.
    * get/set/rem weapons at any time, using userdata weapon objects.

* Game (?) functions capable of
    * get/set inventory objects (userdata objects)
    * open/close store at any time
    * manipulate the store with code (add/rem/buy/etc items)
    * get/set/rem rep/cores/power/maxpower/resistance/
    * get the current mission
    * enter/exit arbitrary mission with code
    * add/remove islands

* BoardClass functions capable of
    * knowing if the board is used in a tip image or not
    * zoom in/out + pan to be able to create non 8x8 missions

* Store userdata object?
* Island userdata object?
* Pilot skills userdata object?

## Less hardcoding

* Allow new pilots to be added to the FTL pilots list for strange pods
* Allow any number of mechs in the custom mech selection like the palette selection
    * If that is difficult to do, just having space for three rows of mechs (or any number of rows) in the custom squad selector would be nice
* Allow any number of squads/squad pages
* Allow any number of pilots in the hangar
* Allow a pilot to specify which skills are incompatible (like how Mafan cannot get +2 health)
* Ability to add dummy status effects (icon, name, description)
* Ability to add elements to specific points in the turn order (like fire and electric smoke), including the turn order UI pane
* Ability to change mechs in squad during a run
* Access to passives and pilot level up bonuses
* Allow an island tileset to control the "waterfall" animation from when water is next to a hole
* Allow an island tileset to control the "falling tile" animation instead of using archive always
* Island functions
    * set how many missions you must do to trigger the boss mission
    * set available missions on an island, and the connection between them
    * enter/exit island with code
    * other functions to manipulate island 
