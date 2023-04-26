# Table of Contents

* [modApi.deployment](#modApideployment)
	* [getDeployed](#getDeployed)
	* [getRemaining](#getRemaining)
	* [getSelected](#getSelected)
	* [isDeploymentPhase](#isDeploymentPhase)
	* [isLandingPhase](#isLandingPhase)
* [modApi.events](#events)
	* [onDeploymentPhaseEnd](#onDeploymentPhaseEnd)
	* [onDeploymentPhaseStart](#onDeploymentPhaseStart)
	* [onLandingPhaseStart](#onLandingPhaseStart)
	* [onPawnDeployed](#onPawnDeployed)
	* [onPawnLanded](#onPawnLanded)
	* [onPawnLanding](#onPawnLanding)
	* [onPawnSelectedForDeployment](#onPawnSelectedForDeployment)
	* [onPawnUndeployed](#onPawnUndeployed)
	* [onPawnUnselectedForDeployment](#onPawnUnselectedForDeployment)

&nbsp;

# `modApi.deployment`

A table providing methods to get information about the deployment phase.

&nbsp;

# functions

The following list of functions can be accessed in the table `modApi.deployment`.

&nbsp;

## `getDeployed`

- `table of number` &nbsp; `modApi.deployment:getDeployed()`

Returns a table of unit id's of the deployed units, not currently selected or in the remaining unit pool.

&nbsp;

Example:
```lua
LOGF("List of deployed units: %s",
	save_table(modApi.deployment:getDeployed())
)
```

&nbsp;

## `getRemaining`

- `table of number` &nbsp; `modApi.deployment:getRemaining()`

Returns a table of unit id's of the remaining units, not currently selected or deployed.

&nbsp;

Example:
```lua
LOGF("List of remaining units: %s",
	save_table(modApi.deployment:getRemaining())
)
```

&nbsp;

## `getSelected`

- `number` &nbsp; `modApi.deployment:getSelected()`

Returns the unit id of the unit in the cursor that currently ready to be deployed. If there is no unit to deploy, or if called anytime other than during the deployment phase, this method will return `nil`.

&nbsp;

Example:
```lua
LOGF("Unit with id %s is selected",
	modApi.deployment:getSelected()
)
```

&nbsp;

## `isDeploymentPhase`

- `boolean` &nbsp; `modApi.deployment:isDeploymentPhase()`

Returns `true` if called during the deployment phase, or `false` if called anywhere else. The deployment phase is considered to last from the player is allowed to start placing mechs, until the last mech has landed.

&nbsp;

Example:
```lua
LOG("isDeploymentPhase is",
	modApi.deployment:isDeploymentPhase()
)
```

&nbsp;

## `isLandingPhase`

- `boolean` &nbsp; `modApi.deployment:isLandingPhase()`

Returns `true` if called during the landing phase, or `false` if called anywhere else. The landing phase is considered to last from the first mech begins descending, until the last mech has landed.

&nbsp;

Example:
```lua
LOG("isLandingPhase is",
	modApi.deployment:isLandingPhase()
)
```

&nbsp;

# events

The deployment module tracks state changes during the deployment phase. The following events are accessed in `modApi.events`, and can be subscribed to by any mod. Every subscriber will be called when the individual events are dispatched.

&nbsp;

## `onDeploymentPhaseEnd`

Dispatched when the deployment phase ends.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler()`

Example:
```lua
local handler = function()
	LOG("onDeploymentPhaseEnd")
end

modApi.events.onDeploymentPhaseEnd:subscribe(handler)
```

&nbsp;

## `onDeploymentPhaseStart`

Dispatched when the deployment phase starts.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler()`

Example:
```lua
local handler = function()
	LOG("onDeploymentPhaseStart")
end

modApi.events.onDeploymentPhaseStart:subscribe(handler)
```

&nbsp;

## `onLandingPhaseStart`

Dispatched when the landing phase starts.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler()`

Example:
```lua
local handler = function()
	LOG("onLandingPhaseStart")
end

modApi.events.onLandingPhaseStart:subscribe(handler)
```

&nbsp;

## `onPawnDeployed`

Dispatched when a unit is deployed.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Deployed", Board:GetPawn(pawnId):GetType())
end

modApi.events.onPawnDeployed:subscribe(handler)
```

&nbsp;

## `onPawnLanded`

Dispatched when a unit lands.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Landed", Board:GetPawn(pawnId):GetType())
end

modApi.events.onPawnLanded:subscribe(handler)
```

&nbsp;

## `onPawnLanding`

Dispatched when a unit begins landing.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Landing", Board:GetPawn(pawnId):GetType())
end

modApi.events.onPawnLanding:subscribe(handler)
```

&nbsp;

## `onPawnSelectedForDeployment`

Dispatched when a unit is selected for deployment.

_**NOTE**: Selected for deployment is different from a unit actually being selected._

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Selected", Board:GetPawn(pawnId):GetType())
end

modApi.events.onPawnSelectedForDeployment:subscribe(handler)
```

&nbsp;

## `onPawnUndeployed`

Dispatched when a unit is no longer deployed.

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Undeployed", Board:GetPawn(pawnId):GetType())
end

modApi.events.onPawnUndeployed:subscribe(handler)
```

&nbsp;

## `onPawnUnselectedForDeployment`

Dispatched when a unit is unselected for deployment.

_**NOTE**: Selected for deployment is different from a unit actually being selected._

&nbsp;

Handler function signature:
- `void` &nbsp; `handler(int pawnId)`

Example:
```lua
local handler = function(pawnId)
	LOGF("%s Unselected", Board:GetPawn(pawnId):GetType())
end

modApi.events.onPawnUnselectedForDeployment:subscribe(handler)
```

&nbsp;
