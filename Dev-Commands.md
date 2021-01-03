# Dev Commands
These are commands for the developers. If you're not a developer...

![Get Outta Here!](https://media.giphy.com/media/3s94UdhKy9mcCwhRrm/giphy.gif)

Anyways here are the commands:

**Note:** To run the commands, use the following syntax:
`npm run <COMMAND>`

| Command         | Description                                             | Same as
| --------------- | ------------------------------------------------------- | -------------------------------------
| `start:webpack` | Starts webpack dev process.                             | `webpack --mode=development --watch`
| `start:jekyll`  | Starts jekyll dev process.                              | `bundle exec jekyll serve --livereload -o`
| `start`         | Starts webpack and jekyll dev process together.         | --
| `build:webpack` | Builds webpack (bundles javascript in production mode). | `webpack --mode=production`
| `build:jekyll`  | Builds jekyll site.                                     | `bundle exec jekyll build`
| `build`         | Builds webpack and jekyll.                              | --