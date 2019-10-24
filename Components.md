To create a reusable component, create a new JS File, preferable in this format: "name.component.js" and save it in a subdirectory. Please don't place these files in the root of your application.

If you want syntax highlighting for the ES6 multiline string, install the VSCode plugin 'es6-string-html'.


```js
export class LoginComponent {
  constructor(state) {
    this.state = state;
    this.selector = 'login'
  }
  render() {
    /*html*/
    return `<div></div>`
}
```

You need to define the variable selector and implement the render function.

render(): This will be called by the engine and the result will be embedded into the Page.
this.selector: specifies the html element for your component. For example: ```js this.selector = 'login'```will render the output of render into any <login> element.
