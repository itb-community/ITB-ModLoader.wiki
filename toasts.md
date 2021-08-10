# Table of Contents

* modApi
    * [toasts](#modapitoasts)
	    * [add](#add)

&nbsp;

# modApi.toasts

A toast is what is shown in the top right corner when an achievement is completed.

Most of the functions in `modApi.toasts` are for internal use. The only public function is [add](#add).

&nbsp;

## `add`

`void` &nbsp; `modApi.toasts:add(achievement)`
| Argument name | Type | Description |
|---------------|------|-------------|
| `achievement` | table | A table with fields describing the toast to play |

&nbsp;
When an achievement is completed, it will play a toast with itself as the argument.

Toasts can be played without having an achievement as well. When doing so, you simply pass a table to this function. This table has no required fields, but has the following optional fields:

| Field | Type | Description |
| --- | --- | --- |
| `title` | string | Replaces the "Achievement!" title |
| `name` | string | Displayed name of the toast |
| `tooltip` | string | Displayed tooltip when hovered |
| `image` | string | Path to the toats's displayed image |

&nbsp;
