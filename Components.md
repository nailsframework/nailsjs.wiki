To create a reusable component, create a new JS File, preferable in this format: "name.component.js" and save it in a subdirectory. Please don't place these files in the root of your application.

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