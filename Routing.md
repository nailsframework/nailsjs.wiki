For many websites routing is essential. Therefore a router must not be missing in NailsJS. The router is a component of its own, which can be adapted if necessary. If you want this, please have a look at the source code how it was implemented. The router takes a route, a component and if there exists a guard with the constructor.

First import the Router 
```js
import { Router } from './nails/coreComponents/router.component.js';
````

Then declare it in the Components array:

```js
window.nails = new Nails({
    el: "body", //Start with # to specify id
    data: {
        title: "Your Nails App",
    },
    methods: {
        onInit() {
        },
        onMounted(currentState) {
        },
    },
    components: [
       Router
    ],
    routings: [{
        component: LoginComponent,
        route: 'login',
    },
    {
        component: LoginComponent,
        route: 'lappe',
        guard: guard
    },
    {
        component: ShowcaseComponent,
        route: 'showcase',
    }],
    declarations: [
        Greeter
    ]
});

```