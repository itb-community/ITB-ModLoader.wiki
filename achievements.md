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

_description_missing_

&nbsp;

## `getSquadAchievements`

_description_missing_

&nbsp;

## `reset`

_description_missing_

&nbsp;

## `trigger`

_description_missing_

&nbsp;

## `addProgress`

_description_missing_

&nbsp;

## `isComplete`

_description_missing_

&nbsp;

## `isProgress`

_description_missing_

&nbsp;

## `getProgress`

_description_missing_

&nbsp;

## `canBeAdded`

_description_missing_

&nbsp;
