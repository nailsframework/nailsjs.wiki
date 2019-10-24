Dependency injection is a core functionality of a JavaScript framework. Nails manages all your dependencies and you can retrieve them using the state variable.

Let's take the component we created in the component section.
```js

export class LoginComponent {
  constructor(state) {
    this.state = state;
    this.selector = 'login'
    this.greeter = this.state.injector.resolve(Greeter)
  }

  render() {
    /*html*/

    return `
        <div>
          ${this.greeter.greet('Dominic')}
        </div>
      `
  }
}
```

As you can see, we injected the class greeter into our Login Component.