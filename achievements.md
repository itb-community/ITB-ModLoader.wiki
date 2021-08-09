# Table of Contents

* modApi
    * [achievements](#modapi.achievements)
	    * [add](#add)
	    * [get](#get)
	    * [getSquadAchievements](#getSquadAchievements)
	    * [reset](#reset)
	    * [trigger](#trigger)
	    * [addProgress](#addProgress)
	    * [isComplete](#isComplete)
	    * [isProgress](#isProgress)
	    * [getProgress](#getProgress)
	    * [canBeAdded](#canBeAdded)

&nbsp;

# modApi.achievements

_description_missing_

&nbsp;

## `add`

| Argument name | Type | Description |
|---------------|------|-------------|
| `achievement` | table | A table with fields describing the achievement being added |

The `achievement` object, passed as first argument, can have the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `mod_id` | string | (Optional) ID of the mod that the achievement belongs to - defaults to the mod currently initializing/loading |
| `id` | string | ID of the achievement. |
| `name` | string | Name of the achievement. |
| `image` or `img` | string | Path to the image that will be shown for the achievement. The image will automatically be shown in grayscale while locked. |
| `tooltip` or `tip` | string | Description text for the achievement, shown when mousing over it. |
| `objective` | table | (Optional) Table defining objectives that must be met before the achievement is unlocked. For example, if the table contains `progress = 2`, then the `tip` text can use `$progress` in its text and "0/2" will be displayed, with the first number increasing as `progress` increases toward the objective value. Numeric and Boolean objectives are supported. |
| `addReward` | function | _to_be_added_ |
| `remReward` | function | _to_be_added_ |
| `squad` | string | (Optional) ID of the squad that the achievement belongs to. Setting this value will cause the achievement to be displayed on the "Squad Based" pane of the mod achievements menu, and the first 3 squad achievements will be shown in the hangar screen and pause menu when using that squad. |
| `global` | string | (Optional) Setting this field to a string will cause the achievement to be shown on the "Global" pane of the mod achievements menu, in a sub-pane with title = `string`. This field overrides `squad`. Multiple mods can use the same `string` to group their global achievements together. If `global` and `squad` are both excluded, the achievements will be placed in a "Global" sub-pane with an auto-generated name based on the parent mod name. |
| `secret` | boolean | (Optional) Setting this field to true will cause a generic question mark icon to be displayed for the achievement while it is locked, instead of a grayscale version of the achievement image. |

_description_missing_

&nbsp;

## `get`

table &nbsp; `modApi.achievements:get()`
| Argument name | Type | Description |
|---------------|------|-------------|

&nbsp;
Returns a table of all achievments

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

## `getSquadAchievements`

table &nbsp; `modApi.achievements:getSquadAchievements(squad_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `squad_id` | string | Id of squad |

&nbsp;
Returns a table of all achievements added for squad with specified `squad_id`.

&nbsp;

## `reset`

table &nbsp; `modApi.achievements:reset(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Resets the progress on for achievement with specified `achievement_id` added by mod with specified `mod_id`.

&nbsp;

## `trigger`

table &nbsp; `modApi.achievements:trigger(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Sets the completion status of an achievement to completed.

&nbsp;

table &nbsp; `modApi.achievements:trigger(mod_id, achievement_id, status)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |
| `status` | boolean or table | new achievement completion state |

&nbsp;
Modifies the completion state of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

Sets the completion status of an achievement to completed if `status` is `true`, or incompleted if `false`.

If status is a table, it carries on to call [addProgress](#addProgress) with the same arguments.

&nbsp;

## `addProgress`

table &nbsp; `modApi.achievements:addProgress(mod_id, achievement_id, progress)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |
| `progress` | boolean or table | The progress to add |

&nbsp;
Adds the specified `progress` for the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

The data type for `progress` must match the achievement's [objective](#add). This `progress` is added to the current `progress` of the achievement. If all entries in `progress` becomes equal to or greater than the corresponding entries in [objective](#add), then the achievement's completion state is set to complete.

&nbsp;

## `isComplete`

table &nbsp; `modApi.achievements:isComplete(mod_id, achievement_id)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |

&nbsp;
Checks the completion state of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`. Returns `true` if it is complete, or `false` if it is not.

## `isProgress`

table &nbsp; `modApi.achievements:isProgress(mod_id, achievement_id, progress)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `mod_id` | string | Id of mod |
| `achievement_id` | string | Id of achievement |
| `progress` | boolean or table | The progress to compare |

&nbsp;
Checks the progress state of the achievement with the specified `achievement_id` added by mod with the specified `mod_id`.

The data type for `progress` must match the achievement's [objective](#add). This `progress` is compared to the achievement's [objective](#add). If all entries in `progress` is equal to or greater than the corresponding entries in [objective](#add), then it returns `true`; otherwise `false`.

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

## `canBeAdded`

table &nbsp; `modApi.achievements:canBeAdded()`
| Argument name | Type | Description |
|---------------|------|-------------|
Returns `true` if achievements can be added, or `false` if they can't.

Achievements can't be added after mods have finished initialization.

&nbsp;
