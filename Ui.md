This is a Preliminary description of the Ui class. Many methods remain to be described, and some fields and/or methods may need to be updated with verified information.

# Table of Contents

* [Ui](#Ui)
  * [Fields](#Fields)
	* [root](#root)
	* [parent](#parent)
	* [children](#children)
    * [decorations](#decorations)
    * [animations](#animations)
	* [ignoreMouse](#ignoreMouse)
	* [visible](#visible)
	* [translucent](#translucent)
	* [disabled](#disabled)
	* [x](#x)
	* [y](#y)
	* [w](#w)
	* [h](#h)
	* [dx](#dx)
	* [dy](#dy)
    * [alignH](#alignH)
    * [alignV](#alignV)
    * [padl](#padl)
    * [padt](#padt)
    * [padr](#padr)
    * [padb](#padb)
	* [screenx](#screenx)
	* [screeny](#screeny)
    * [innerWidth](#innerWidth)
    * [innerHeight](#innerHeight)
	* [hovered](#hovered)
	* [pressed](#pressed)
	* [focused](#focused)
	* [containsMouse](#containsMouse)
  * [Methods](#Methods)
	* [add](#add)
	* [addTo](#addTo)
	* [detach](#detach)
	* [setroot](#setroot)
	* [settooltip](#settooltip)
	* [caption](#caption)
	* [decorate](#decorate)
	* [setTranslucent](#setTranslucent)
	* [show](#show)
	* [hide](#hide)
	* [setfocus](#setfocus)
	* [hacsfous](#hacsfous)
	* [pos](#pos)
	* [posCentered](#posCentered)
	* [setxpx](#setxpx)
	* [setypx](#setypx)
	* [pospx](#pospx)
	* [width](#width)
	* [height](#height)
	* [size](#size)
	* [widthpx](#widthpx)
	* [heightpx](#heightpx)
	* [padding](#padding)
	* [anchor](#anchor)
	* [anchorH](#anchorH)
	* [anchorV](#anchorV)
	* [crop](#crop)
	* [clip](#clip)
	* [wheel](#wheel)
	* [mousedown](#mousedown)
	* [mouseup](#mouseup)
	* [mousemove](#mousemove)
	* [dragWheel](#dragWheel)
	* [startDrag](#startDrag)
	* [stopDrag](#stopDrag)
	* [dragMove](#dragMove)
	* [keydown](#keydown)
	* [keyup](#keyup)
	* [updateContainsMouse](#updateContainsMouse)
	* [updateHoveredState](#updateHoveredState)
	* [updateTooltipState](#updateTooltipState)
	* [update](#update)
	* [relayout](#relayout)
	* [draw](#draw)
	* [clicked](#clicked)
	* [mouseEntered](#mouseEntered)
	* [mouseExited](#mouseExited)
	* [swapSiblings](#swapSiblings)
	* [bringUp](#bringUp)
	* [bringDown](#bringDown)
	* [bringToTop](#bringToTop)

&nbsp;

# Ui

Ui is the base class of all ui elements. A ui element can be instances of derived classes of Ui, but must always be an instance of Ui.

## `Ui`

| Argument name | Type | Description |
|---------------|------|-------------|

&nbsp;

Returns a new ui element instance of class Ui with the following fields and functions:

&nbsp;

# Fields

&nbsp;

## `root`

The root element of this ui element. Normally all elements are attached to the same root, which is automatically updated and drawn by the mod loader.

&nbsp;

## `parent`

The direct parent of the ui element. Automatically set when using the methods [add](#add) and [addTo](#addTo).

&nbsp;

## `children`

A list of children elements. Ui elements are added to children when using the methods [add](#add) and [addTo](#addTo).

&nbsp;

## `decorations`

A list of decorations elements. Without decorations, an element will be completely invisible. Decorations are what describes the visual representation of the element.

## `animations`

_description_missing_

&nbsp;

## `ignoreMouse`

If this field is set to `true`, then mouse events will be ignored; it can not be focused; and it can not contain the mouse. It becomes a purely visual element.

&nbsp;

## `visible`

If this field is set to `true`, then it will not be drawn; mouse events will be ignored; it can not be focused; and it can not contain the mouse. It is as if the element does not exist for all intents and purposes.

Set by [show](#show) and [hide](#hide).

&nbsp;

## `translucent`

If this field is set to `true`, then it can not be [hovered](#hovered), [focused](#focused). It will receive mouse events, but it will not consume them. It is if the mouse events pass through the element.

&nbsp;

## `disabled`

Setting this field to `true` doesn't do anything by default, but many derived classes of Ui as well as some decorations use it to change the functionality or appearance of the element.

&nbsp;

## `x`

If [alignH](#alignH) is `nil` or `"left"`: x coordinate of the ui element, measured from the parent's left padded edge.

If [alignH](#alignH) is `"right"`: x coordinate of the ui element's right edge, measured from the parent's right padded edge.

See [padding](#padding)

&nbsp;

## `y`

If [alignV](#alignV) is `nil` or `"top"`: y coordinate of the ui element, measured from the parent's top padded edge.

If [alignV](#alignV) is `"bottom"`: y coordinate of the ui element's bottom edge, measured from the parent's bottom padded edge.

See [padding](#padding)

&nbsp;

## `w`

Width in pixels of the ui element.

&nbsp;

## `h`

Height in pixels of the ui element.

&nbsp;

## `dx`
A variable used to horizontally shift all of its children by this amount. Defaults to 0, and is usually only used by scrolling Ui classes.

&nbsp;

## `dy`
A variable used to vertically shift all of its children by this amount. Defaults to 0, and is usually only used by scrolling Ui classes.

&nbsp;

## `alignH`

Horizontal alignment of the ui element. Tells the parent element how this element would like to be aligned by its parent. Accepted values are `"left"`, `"center"` and `"right"`. Defaults to `left` if not set.

&nbsp;

## `alignV`

Vertical alignment of the ui element. Tells the parent element how this element would like to be aligned by its parent. Accepted values are `"top"`, `"center"` and `"bottom"`. Defaults to `top` if not set.

&nbsp;

## `padl`

Left padding of the ui element. If a child's [alignH](#alignH) is `nil`, `"left"` or `"center"` its x coordinate will be shifted to the right by this amount.

Certain `___Layout` Ui classes will also use [padding](#padding) to contain its children elements within its area.

&nbsp;

## `padt`

Top padding of the ui element. If a child's [alignV](#alignV) is `nil`, `"top"` or `"center"` its y coordinate will be shifted down by this amount.

Certain `___Layout` Ui classes will also use [padding](#padding) to contain its children elements within its area.

&nbsp;

## `padr`

Right padding of the ui element. If a child's [alignH](#alignH) is `"right"` its x coordinate will be shifted up by this amount.

Certain `___Layout` Ui classes will also use [padding](#padding) to contain its children elements within its area.

&nbsp;

## `padb`

Bottom padding of the ui element. If a child's [alignV](#alignV) is `"bottom"` its y coordinate will be shifted up by this amount.

Certain `___Layout` Ui classes will also use [padding](#padding) to contain its children elements within its area.

&nbsp;

## `screenx`

The x coordinate relative to the screen of the ui element. Is automatically set by [Ui.relayout](#relayout).

&nbsp;

## `screeny`

The y coordinate relative to the screen of the ui element. Is automatically set by [Ui.relayout](#relayout).

&nbsp;

## `innerWidth`

The minimum width needed to contain all of its children. Automatically calculated in [relayout](#relayout)

&nbsp;

## `innerHeight`

The minimum height needed to contain all of its children. Automatically calculated in [relayout](#relayout)

&nbsp;

## `hovered`

Is `true` if the element is hovered by the mouse cursor; otherwise `false`. This field is automatically set in [updateHoveredState](#updateHoveredState), and should normally not be manually modified.

&nbsp;

## `pressed`

Is `true` if the element is pressed by the left mouse button; otherwise `false`. This field is automatically set by mouse down events, and should normally not be manually modified.

&nbsp;

## `focused`

Is `true` if the element was the hovered element on the last button down event; otherwise `false`. If this element is `focused`, then key events will be passed to it. This field is automatically set by mouse down events, and should normally not be manually modified **(verification needed)**.

&nbsp;

## `containsMouse`

Is `true` if the element contains the mouse cursor; otherwise `false`. This field is automatically set in [updateContainsMouse](#updateContainsMouse), and should normally not be manually modified.

&nbsp;

# Methods

&nbsp;

## `setxpx`

| Argument name | Type | Description |
|---------------|------|-------------|
| `x` | number | position x |

Sets the element's x coordinate relative to the parent's x coordinate (+padding) to the specified x coordinate.
&nbsp;

Returns itself.

&nbsp;

## `setypx`

| Argument name | Type | Description |
|---------------|------|-------------|
| `y` | number | position y |

Sets the element's y coordinate relative to the parent's y coordinate (+padding) to the specified y coordinate.
&nbsp;

Returns itself.

&nbsp;

## `pospx`

| Argument name | Type | Description |
|---------------|------|-------------|
| `x` | number | position x |
| `y` | number | position y |

Sets the element's position relative to the parent's position (+padding) to the specified coordinates.
&nbsp;

Returns itself.

&nbsp;

## `width`

| Argument name | Type | Description |
|---------------|------|-------------|
| `width` | number | The width in percent of the parent element |

Sets the width of this element to a portion of the width of the parent element.
&nbsp;

Returns itself.

&nbsp;

## `height`

| Argument name | Type | Description |
|---------------|------|-------------|
| `height` | number | The height in percent of the parent element |

Sets the height of this element to a portion of the height of the parent element.
&nbsp;

Returns itself.

&nbsp;

## `size`

| Argument name | Type | Description |
|---------------|------|-------------|
| `width` | number | The width in percent of the parent element |
| `height` | number | The width in percent of the parent element |

Sets the width and height of this element to a portion of the width and height of the parent element.
&nbsp;

Returns itself.

&nbsp;

## `widthpx`

| Argument name | Type | Description |
|---------------|------|-------------|
| `width` | number | Width in pixels |

Sets the width of this element to the specified width.
&nbsp;

Returns itself.

&nbsp;

## `heightpx`

| Argument name | Type | Description |
|---------------|------|-------------|
| `height` | number | Height in pixels |

Sets the height of this element to the specified height.
&nbsp;

Returns itself.

&nbsp;

## `padding`

| Argument name | Type | Description |
|---------------|------|-------------|
| `padding` | number | The amount of padding to add in all directions |

Adds an amount of padding to each side of the ui element.
Padding is used to reduce the available area for children.
If for example a child calls `width(x)`, its width will be set to `[x * (parent.w - parent.padl - parent.padr)]`
&nbsp;

Returns itself.

    padt: top padding
    padr: right padding
    padb: bottom padding
    padl: left padding

| <----------- Ui.w -------------> |
|-|

| padl | <- children -> | padr |
|-|-|-|

&nbsp;

## `padding`

| Argument name | Type | Description |
|---------------|------|-------------|
| `padding` | number | The amount of padding to add in all directions |

&nbsp;

## `add`

| Argument name | Type | Description |
|---------------|------|-------------|
| `child` | table | _to_be_added_ |
| `index` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `remove`

| Argument name | Type | Description |
|---------------|------|-------------|
| `child` | table | _to_be_added_ |

_description_missing_

&nbsp;

## `addTo`

| Argument name | Type | Description |
|---------------|------|-------------|
| `parent` | table | _to_be_added_ |
| `index` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `detach`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `setroot`

| Argument name | Type | Description |
|---------------|------|-------------|
| `root` | table | _to_be_added_ |

_description_missing_

&nbsp;

## `settooltip`

| Argument name | Type | Description |
|---------------|------|-------------|
| `text` | string | _to_be_added_ |
| `title` | string | _to_be_added_ |
| `static` | boolean | _to_be_added_ |

_description_missing_

&nbsp;

## `settooltip`

| Argument name | Type | Description |
|---------------|------|-------------|
| `text` | string | _to_be_added_ |
| `title` | string | _to_be_added_ |
| `static` | boolean | _to_be_added_ |

_description_missing_

&nbsp;

## `show`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `hide`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `setfocus`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `hasfocus`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `decorate`

| Argument name | Type | Description |
|---------------|------|-------------|
| `decorations` | table | _to_be_added_ |

_description_missing_

&nbsp;

## `pos`

| Argument name | Type | Description |
|---------------|------|-------------|
| `x` | number | _to_be_added_ |
| `y` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `posCentered`

| Argument name | Type | Description |
|---------------|------|-------------|
| `x` | number | _to_be_added_ |
| `y` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `caption`

| Argument name | Type | Description |
|---------------|------|-------------|
| `text` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `setTranslucent`

| Argument name | Type | Description |
|---------------|------|-------------|
| `translucent` | string | _to_be_added_ |
| `cascade` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `anchor`

| Argument name | Type | Description |
|---------------|------|-------------|
| `alignH` | string | _to_be_added_ |
| `alignV` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `anchorH`

| Argument name | Type | Description |
|---------------|------|-------------|
| `alignH` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `anchorV`

| Argument name | Type | Description |
|---------------|------|-------------|
| `alignV` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `crop`

| Argument name | Type | Description |
|---------------|------|-------------|
| `crop` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `clip`

| Argument name | Type | Description |
|---------------|------|-------------|
| `clip` | string | _to_be_added_ |

_description_missing_

&nbsp;

## `wheel`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |
| `y` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `mousedown`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |
| `button` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `mouseup`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |
| `button` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `mousemove`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `dragWheel`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |
| `y` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `startDrag`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `stopDrag`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |
| `button` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `dragMove`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `keydown`

| Argument name | Type | Description |
|---------------|------|-------------|
| `keycode` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `keyup`

| Argument name | Type | Description |
|---------------|------|-------------|
| `keycode` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `updateContainsMouse`

| Argument name | Type | Description |
|---------------|------|-------------|
| `mx` | number | _to_be_added_ |
| `my` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `updateHoveredState`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `updateTooltipState`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `update`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `relayout`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `draw`

| Argument name | Type | Description |
|---------------|------|-------------|
| `screen` | userdata | _to_be_added_ |

_description_missing_

&nbsp;

## `clicked`

| Argument name | Type | Description |
|---------------|------|-------------|
| `button` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `mouseEntered`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `mouseExited`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `swapSiblings`

| Argument name | Type | Description |
|---------------|------|-------------|
| `destIndex` | number | _to_be_added_ |

_description_missing_

&nbsp;

## `bringUp`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `bringDown`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_

&nbsp;

## `bringToTop`

| Argument name | Type | Description |
|---------------|------|-------------|

_description_missing_
