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

If you reload the page now, you will see the text "I'm here when boolValue is true" rendert somewhere in your page.

What happend?

Nails detected the directive in your element and indexed the element to the active elements. Also it linked boolValue to your element. 

You can test this, by opening your dev tools and enter 
```js
nails.state.data.boolValue=false
``` 
into your console. The element will disappear instantly.


Of course you can do much more with directives.

Nails also features n-for which is basically  a for loop which renders the DOM.

Heres an example

```html

<table style="width:100%">
      <tr>
          <th>Firstname</th>
          th>Lastname</th>
          <th>Age</th>
      </tr>
      <tr n-for="let object of sample">
          <td>{{object.name}}</td>
          <td>{{object.lastname}}</td>
          <td>{{whoami}}</td>
      </tr>
  
</table>
```

**Note for Framework developers:**

NailsJS will let the directive render the content of all child attributes first, before the engine will render everything else. For that reason, please don't remove any interpolation which are not subject of your directive.



