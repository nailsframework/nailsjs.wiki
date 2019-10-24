Interpolations are really useful when rendering data into the DOM without always do a innerHTML or an innerText on a element. 

Like many other frameworks, NailsJS uses curly brackets to indicate a interpolation. When NailsJS sees an interpolation, the element is considered as active and the interpolation is replaced with the actual value. 

Sample: 

```html

<div>{{whoami}}</div>

```
Keep in mind, the whoami variable has to be declared in the nails instance.