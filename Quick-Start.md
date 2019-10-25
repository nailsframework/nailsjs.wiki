For a quick start with Nails, please use the cli to generate your project.

```bash
npm -i -g @nailsframework/cli

nails new <project-name>

```

Thereafter a new instance should be generated and if everything worked as expected, the dev server should be already running.

in the index.html please change the
```html
<script src="dist/bundle.js"></script>
```

to this:

```html
<script src="bundle.js"></script>
```

To start the server manually, run 
```bash
npm start
```

And change the Webpack mode form Production to development

