For accessibility reasons we can isolate a given area's elements' focusable states.
For instance, we may want to prevent a section from being accessed via the tab key until the section is visible.

Focus Triggers are here to take care of these needs.
We can trigger a focus event by simply adding `data-focus`, to our trigger element.

Focus Triggers have several states.
* `reset` Will assign the next tab action to the top of the page.
* `head` To be targeted as the first focusable element to your unique content.
* `end` Applied to end of the globally accessible 

##Usage

`<button data-focus="reset">Close Tab</button>`


***


Note: This component could be enhanced by creating these rules dynamically based on a single "focus group".
