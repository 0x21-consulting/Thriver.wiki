Adding An Off-Canvas sidebar can be easily done by setting up a small set of prerequisites.

1. Create the toggle switch via HTML
2. Initiate the off-canvas sidebar width via LESS
3. Create the off canvas element via HTML

***

## Create the toggle switch via HTML
Creating a button to toggle your off-canvas element can be done so by simply declaring a set of data-values to the toggle element. Any element is applicable, but for this demonstration we will use a `button` element.

`<button data-sidebar="donate" data-width="356" data-position="left">Donate</button>`

In the above demonstration the following is occurring:
* `data-sidebar`: declares which `section` contained in the off-canvas container to display. The value should equal that of the correlating off-canvas section's ID.
* `data-width`: Adds the correct body class regarding width when the sidebar is open which we will later target via LESS. Any numerical value is sufficient.
* `data-position`: Adds the correct body class for which side of the viewport the off-canvas element arrive from. "left" and "right" are acceptable parameters.


***


##Initiate the off-canvas sidebar width via LESS
Once you have declared a toggle switch for your new off-canvas sidebar. You need to add the width which you had specified on the toggle switch's `data-width` attribute to the canvas initializer mixin.

Within the "Canvas" Thriver theme folder, the file `theme.import.less` contains a line reading something like:

`@offCanvasWidths : 356,656,700,1100;`. 

This variable can take infinite values and should contain a value for each width declared via the `data-width` attribute applied to your toggle switch.

***

##Create the off canvas element via HTML
Lastly we need to create element we wish to toggle display.
Within the `base.html` theme file can be found: `aside.offCanvas`.
This element contains `section` elements which make up the offCanvas panel's content.

1. Create a new `section` element anywhere within the `aside.offCanvas` element.
2. Add an `ID` attribute with a `value` which coincides with your toggle switch's `data-sidebar` attribute.

(This portion is under development)


***

_This page is subject to change as the Thriver file tree evolves._