For accessibility reasons we can isolate a given area's elements' focusable states.
For instance, we may want to prevent a section from being accessed via the tab key until the section is visible.

Focus Groups are here to take care of these needs.
We can control the focusability of a given area by adding a few datasets to the container of said focusable elements.

First we add a `data-focus` attribute.
Options include:
* `global` Makes the group always accessible regardless of UI states.
* `group` This should be applied to any pieces of context only visible during a specific UI state.

Then we need to toggle focusability of elements within said `data-focus-group`. We do this by modifying the attribute, `data-active`.
All elements remain accessible by default. Setting `data-active` equal to `false` will render the group temporarily unavailable until the data-focus-state is reverted back to `active` or removed programmatically.

Note that it is important to give any element working as a `data-focus` a unique id attribute.

***


Example

`<section data-focus="group" data-active="true">...</section>`
