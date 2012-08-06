# Loaders

## Included

* [`raw`](https://github.com/sokra/webpack-raw-loader): Loads raw content of a file (as utf-8)
* [`json`](https://github.com/sokra/webpack-json-loader) (default at `.json`): Loads file as JSON
* [`jade`](https://github.com/sokra/webpack-jade-loader) (default at `.jade`): Loads jade template and returns a function
* [`coffee`](https://github.com/sokra/webpack-coffee-loader) (default at `.coffee`): Loads coffee-script like javascript
* [`css`](https://github.com/sokra/webpack-css-loader): Loads css file with resolved imports and returns css code
* [`less`](https://github.com/sokra/webpack-less-loader): Loads and compiles a less file and returns css code
* [`val`](https://github.com/sokra/webpack-val-loader): Excutes code as module and consider exports as javascript code
* [`bundle`](https://github.com/sokra/webpack-bundle-loader): Wraps request in a `require.ensure` block
* [`file`](https://github.com/sokra/webpack-file-loader): Emits the file into the output folder and returns the (relative) url (`file/{ext}` for some extensions)
* [`style`](https://github.com/sokra/webpack-style-loader): Adds result of javascript execution to DOM
* [`script`](https://github.com/sokra/webpack-script-loader): Executes a javascript file once in global context (like in script tag), requires are not parsed. Use this to include a library. ex. `require("script!./jquery.min.js")`. This is synchron, so the `$` variable is available after require.


## Not included, but cool too

* [`i18n`](https://github.com/sokra/webpack-i18n-loader): Multi language support, code splitting included
* [`url`](https://github.com/sokra/webpack-url-loader): The url loader works like the file loader, but can return a Data Url if the file is smaller than a limit.
* [`worker`](https://github.com/sokra/webpack-worker-loader): The worker loader creates a WebWorker for the provided file. The bundling of dependencies of the Worker is transparent.