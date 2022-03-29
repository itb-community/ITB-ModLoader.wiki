# Table of Contents

* modApi
    * [achievements](#modapiachievements)
	    * [add](#add)
	    * [addProgress](#addProgress)
	    * [canBeAdded](#canBeAdded)
	    * [get](#get)
	    * [getProgress](#getProgress)
	    * [getSquadAchievements](#getSquadAchievements)
	    * [isComplete](#isComplete)
	    * [isProgress](#isProgress)
	    * [reset](#reset)
	    * [trigger](#trigger)

&nbsp;

# modApi.achievements

A table containing all functions to add and manipulate achievements.

All added achievements will be displayed in-game the mod content's achievement screen located in:

&nbsp;
`Main Menu` > `Mod Contents` > `Achievemenets`

If Development Mode is enabled, achievements can be toggled in the achievement screen by clicking them with the mouse button. This can be useful when developing mods with achievements in them.

&nbsp;
`Main Menu` > `Mod Contents` > `Configure Mod Loader` > `Development Mode`


&nbsp;

## `add`

void &nbsp; `modApi.achievements:add(achievement)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `achievement` | table | A table with fields describing the achievement being added |

&nbsp;

The `achievement` object, passed as first argument, has the following necessary fields:

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Id of the achievement |
| `name` | string | Name of the achievement |
| `image` | string | Path to the achievement's displayed image |

&nbsp;

The `achievement` object can have the following additional optional fields:

| Field | Type | Description |
| --- | --- | --- |
| `tooltip` | string | The achievement's displayed tooltip when hovered |
| `objective` | varies | The achievement's objective |
| `global` | string | The global bucket to place this achievement in |
| `squad` | string | The squad bucket to place this achievement in |
| `secret` | boolean | Whether the this achievement is hidden or not |
| `addReward` | function | A function that will be invoked when the achievement goes from incomplete to complete |
| `remReward` | function | A function that will be invoked when the achievement goes from complete to incomplete |

&nbsp;

Adds an achievement with the specified `id`, `name` and `image` to the mod content's achievement screen.

If `global` is specified, then the achievement will be placed in a bucket with the same name, on the right side on the achievement screen. Different mods can put achievements in the same bucket.

If `squad` is specified, then the achievement will be placed in a bucket with the name of the associated squad, on the left side on the achievement screen. See [modApi:addSquad](../modApi#modApiaddSquad) on how to set a squad id for your squad.

If `secret` is specified, then the achievement will not reveal its image or description until after the achievement has been completed.

&nbsp;
#### `objective`

An achievement's initial progress and the completion goal depends on the type of `objective` it has.

| Objective | Initial state | Completion goal |
| --- | --- | --- |
| `true` | `false` | `true` |
| `number` | `0` | Greater than or equal to the objective |
| `string` | `false` | `true` |

If an achievement has no specified `objective`, it will be given the `objective`: `true`.

A `string` `objective` is functionally the same as a `boolean` `objective`. The difference is how the former can customize the substituted [tooltip](#tooltip) text.

The `objective` can also be a `table` of subobjectives. The subobjectives will follow the same rules as a single objective; but all subobjectives must be completed for an achievement to count as complete.

&nbsp;
#### `tooltip`

While the `tooltip` can be a plain `string`, it can also include substitution keys to display an achievement's progress in a variety of ways.

For single objective achievements, the substitution key is `$`, and for multi-objective achievements, the substitution key for a single subobjective is `$` followed by its key in the `objective` table.

Depending on an objective's type, the substitued text will vary:

| Objective type | Substitution text when incomplete | Substitution text when completed |
| --- | --- | --- |
| `boolean` | Incomplete | Complete |
| `string` | [objective's text up until "`|`"] | [objective's text after "`|`"] |
| `number` | [progress] / [objective] | [progress] / [objective] |

&nbsp;

## `addProgress`

void &nbsp; `modApi.achievements:addProgress(mod_id, achievement_id, progress)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |
| `progress` | boolean or table | The progress to add |

&nbsp;
Adds the specified `progress` for the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

The data type for `progress` must match the achievement's [objective](#add). This `progress` is added to the current `progress` of the achievement. If all entries in `progress` becomes equal to or greater than the corresponding entries in [objective](#add), then the achievement's completion state is set to complete.

&nbsp;

## `canBeAdded`

boolean &nbsp; `modApi.achievements:canBeAdded()`

&nbsp;
Returns `true` if achievements can be added, or `false` if they can't.

Achievements can't be added after mods have finished initialization.

&nbsp;

## `get`

table &nbsp; `modApi.achievements:get()`

&nbsp;
Returns a table of all achievments, arranged by mod_id's

&nbsp;

table &nbsp; `modApi.achievements:get(mod_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |

&nbsp;
Returns a table of all achievements added by mod with specified `mod_id`.

&nbsp;

table &nbsp; `modApi.achievements:get(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Returns the achievement table for the specified `achievement_id` added by mod with specified `mod_id`.

&nbsp;

## `getProgress`

table &nbsp; `modApi.achievements:getProgress(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Returns the current progress table of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

&nbsp;

## `getSquadAchievements`

table &nbsp; `modApi.achievements:getSquadAchievements(squad_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `squad_id` | string | Id of squad |

&nbsp;
Returns a table of all achievements added for squad with specified `squad_id`.

&nbsp;

## `isComplete`

boolean &nbsp; `modApi.achievements:isComplete(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Checks the completion state of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`. Returns `true` if it is complete, or `false` if it is not.

## `isProgress`

boolean &nbsp; `modApi.achievements:isProgress(mod_id, achievement_id, progress)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |
| `progress` | boolean or table | The progress to compare |

&nbsp;
Checks the progress state of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

The data type for `progress` must match the achievement's [objective](#add). This `progress` is compared to the achievement's [objective](#add). If all entries in `progress` is equal to or greater than the corresponding entries in [objective](#add), then it returns `true`; otherwise `false`.

&nbsp;

## `reset`

void &nbsp; `modApi.achievements:reset(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Resets the progress on for achievement with specified `achievement_id` added by mod with specified `mod_id`.

&nbsp;

## `trigger`

void &nbsp; `modApi.achievements:trigger(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Sets the completion status of an achievement to completed.

&nbsp;

void &nbsp; `modApi.achievements:trigger(mod_id, achievement_id, status)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |
| `status` | boolean or table | New achievement completion state |

&nbsp;
Modifies the completion state of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

Sets the completion status of an achievement to completed if `status` is `true`, or incompleted if `false`.

If `status` is a table, it carries on to call [addProgress](#addProgress) with the same arguments.

&nbsp;
