With directives you can bind events directly to an element and let the directive code edit the appearance 
of that element accordingly.

Starting with an simple element:

```html
<div></div>
```
Currently this div is not active. This means, it is not indexed as an element which has anything bound to it. An element can have all kind of objects bound to it, but for the sake of simplicity we will use a bool value.

This must be declared in the data object in the constructor.

```js

data: {
 boolValue = true,
} 

```

Done that, we can update our div like this:

```html
<div n-if="boolValue">i'm here when boolValue is true</div>
````
