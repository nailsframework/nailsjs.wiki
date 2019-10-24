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

The class greeter looks like this:

```js
export class Greeter{
    constructor(){
    }
    greet(name){
        return 'Hi, ' + name;
    }

}

```
But to make this work, we need to declair Greeter in our main.js file.

```js

import { LoginComponent } from './components/login.component.js';
import { Nails } from './nails/nails.js'
import { Greeter } from './modules/greeter.module.js';

window.nails = new Nails({
    el: "body",
    data: {
    },
    methods: {
        onInit() {
        },
        onMounted(currentState) {
        },
    },
    components: [
        LoginComponent, NavbarComponent
    ],   
    declarations: [
        Greeter
    ]
});

```

We did so by adding the declarations array to the constructor. The Framework will automatically instantiate it and 
keeps track of it. 