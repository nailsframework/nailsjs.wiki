To create a reusable component, create a new JS File, preferable in this format: "name.component.js" and save it in a subdirectory. Please don't place these files in the root of your application.

```js
export class LoginComponent {
  constructor(state) {
    this.state = state;
    this.selector = 'login'
    this.i = 0;
    this.greeter = this.state.injector.resolve(Greeter)
  }
  incrementCounter() {
    this.i++;
    return this.i;
  }

  render() {
    /*html*/
    return `<div></div>`
}
```