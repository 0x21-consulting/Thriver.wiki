For accessibility reasons we can isolate a given area's elements' focusable states.
For instance, we may want to prevent a section from being accessed via the tab key until the section is visible.

Focus Groups are here to take care of these needs.
We can control the focusability of a given area by adding a unique dataset, `data-focus` to a said focusable elements container. This works in conjunction with the `data-visible` function. (See `data-visible`)

First we add a `data-focus` attribute.
Options include:
* `global` Makes the group always accessible regardless of UI states.
* `group` This should be applied to any pieces of context only visible during a specific UI state.

By adding the `data-focus` attribute to the container, we will first see no results. That is because `data-focus` works in conjunction with `data-visible`.

All elements remain accessible by default. Setting `data-visible` equal to `hidden` will render the group temporarily unavailable until the `data-visible` attribute is reverted back to `visible` or removed programmatically.

**Note that it is important to give any element working as a `data-focus` a unique id attribute.**

***


Example

`<section data-focus="group" data-active="true">...</section>`
