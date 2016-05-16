For accessibility reasons we can isolate a given area's elements' focusable states.
For instance, we may want to prevent a section from being accessed via the tab key until the section is visible.

Focus Groups are here to take care of these needs.
We can control the focusability of a given area by adding a unique dataset, `data-focus` to a said focusable elements container. This works in conjunction with the `aria-hidden` function. (See `aria-hidden`)


***


First we add a `data-focus` attribute.
Options include:
* `global` Makes the group always accessible regardless of UI states.
* `group` This should be applied to any pieces of context only visible during a specific UI state.

By adding the `data-focus` attribute to the container, we will first see no results. That is because `data-focus` works in conjunction with `aria-hidden`.

All elements remain accessible by default. Setting `aria-hidden` equal to `true` will render the group unavailable until the `aria-hidden` attribute is reverted back to `false` or removed programmatically.

***


Example

    //Hide a group from being focused.
    //Setting aria-hidden="false" will make the area focusable
    <section data-focus="group" aria-hidden="true">...</section>
