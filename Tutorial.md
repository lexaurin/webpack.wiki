# THIS IS OLD -> head over to http://webpack.github.io/docs/

# Tutorial

This is a short introduction tutorial into webpack. (or **How To Build A Amazing Web App With Webpack**)

## What Is Webpack?

webpack is a javascript module bundler, like many other (browserify, require.js, ...). But it's more than that. 

Other module bundlers take only care about your static javascript resources. Webpack can take care of all static resources.

Other module bundlers bundle your code base only into a single bundle. Webpack can emit multiple bundles (named chunks) which are loaded on demand.

## A "Normal" App

Let's begin with a simple web app and let's try to make use of webpack step by step.

#### index.html

``` html
<!DOCTYPE html>
<html>
  <head>
    <script type="text/javascript" charset="utf-8" src="jquery.min.js"></script>
    <script type="text/javascript" charset="utf-8" src="app.coffee.js"></script>
    <link rel="stylesheet" href="style.less.css" />
  </head>
  <body>
    <h1>Hello World.</h1>
    <p>Your User-Agent is: <span id="user-agent"></span></p>
  </body>
</html>
```

#### app.coffee

``` coffeescript
$ ->
  # Model:
  userAgent = window.navigator.userAgent

  # View:
  view =
    render: (ua) ->
      $("#user-agent").text ua

  # Controller (render the model):
  view.render userAgent
```

#### style.less

some styles in less.

### Publishing

For publishing this app, you first need to compile `app.coffee` to `app.coffee.js` and `style.less` to `style.less.css`. Than you may open the app.

## Summary

That's a really simple app.

## Step 1: Let's webpack

In the first step we want to use webpack for bundling the single file. Because webpack can handle coffeescript we don't need to convert the `app.coffee`.

### Install Webpack

Use the instructions in the webpack documentation.

```
npm install webpack
npm install webpack -g
```

It's good the have the right version of webpack in your `package.json`, but this is another topic.

### Create The Bundle

```
webpack app.coffee bundle.js
```

### Use The Bundle

We can remove the `app.coffee.js` file from the html and add this line:

``` html
   <script type="text/javascript" charset="utf-8" src="bundle.js"></script>
```

### Summary

The single `app.coffee` file now goes though webpack.

## Step 2: Let's make modules

Because we use webpack now, we can use `require` to load other modules.

We first want to split our code into model, view and controller.

We use CommonJS style modules in this example, but AMD style modules are also possible (or mix both styles). 

#### userAgentModel.coffee

``` coffeescript
module.exports = window.navigator.userAgent
```

#### userAgentView.coffee

``` coffeescript
exports.render = (model) ->
  $("#user-agent").text model
```

#### app.coffee

``` coffeescript
model = require "./userAgentModel.coffee"
view = require "./userAgentView.coffee"
view.render model
```

### Summary

Webpack now takes care of our coffeescript files and bundle them together.

## Step 3: Add external depencencies

We use jQuery in the app. But wait jQuery is javascript. Should it not be a dependency which can be required?

Yes. Let's create a `jquery` web module so it can be required: 

#### userAgentView.coffee

``` coffeescript
$ = require "jquery"
exports.render = (model) ->
  $("#user-agent").text model
```

Not relative require calls are looked up in modules folders. For web modules we can use a folder `"web_modules"`.

So we create a directory structure like this:

``` text
web_modules
 jquery
   index.js
   jquery.min.js
```

#### index.js

``` javascript
require("script!./jquery.min.js"); // run the script
module.exports = jQuery; // export it properly
```

Don't care about the `script!` prefix now. We explain it later.

#### index.html

We can remove the `jquery.min.js` script tag now, because it's in the bundle.

### Summary

All javascript stuff is now bundled.

## Step 4: Other static resources

Step 1 - 3 are typical for module bundlers, but to following steps are unique for webpack.

Our html still contains another static resource: `style.less.css` (compiled from `style.less`).

We want it bundled too! With webpack that's easy:

#### userAgentView.coffee

``` coffeescript
require "style.less"
$ = require "jquery"
exports.render = (model) ->
  $("#user-agent").text model
```

Because webpack can handle `less` the extra step of compiling the `less` file can be omitted.

#### index.html

``` html
<!DOCTYPE html>
<html>
  <head>
    <script type="text/javascript" charset="utf-8" src="bundle.js"></script>
  </head>
  <body>
    <h1>Hello World.</h1>
    <p>Your User-Agent is: <span id="user-agent"></span></p>
  </body>
</html>
```

### Summary

We moved all referenced static resources into the bundle...

## Step 5: Templates

... but there is still a static resource hidden. The html code.

You guess it, we can bundle it too. Because I like `jade` templates:

#### userAgentView.jade

``` jade
h1 Hello World.
p Your User-Agent is: #{model}
```

#### userAgentView.coffee

``` coffeescript
require "style.less"
$ = require "jquery"
template = require "./userAgentView.jade"
exports.render = (model) ->
  $("body").html template
    model: model
```

#### index.html

``` html
<!DOCTYPE html>
<html>
  <head>
    <script type="text/javascript" charset="utf-8" src="bundle.js"></script>
  </head>
  <body></body>
</html>
```

### Summary

So finally we really moved **all** static resources into the bundle!

## Why can webpack handle all that different resources?

You may wonder why webpack can handle javascript, coffeescript, css, less, jade, ... so easily. And we promised to explain the `script!...` we used for the jquery web module.

Webpack uses a technique named "loaders". A loader is a little javascript function running in node.js while compiling. It do some preprocessing for all kind of resources.

Loaders can be prefixed to any require call, seperated by `!`. (You can pipe multiple loaders.)

So consider webpack would not support coffeescript, but you like it and want webpack to support it. You can write a loader for coffeescript:

``` javascript
// coffee-loader/index.js
var coffee = require("coffee-script"); // We need the coffee-script compiler

// A loader must export a function
module.exports = function(coffeescriptSource) {
  // The parameter is given by webpack's loader system and is a string of the content
  // of the file loaded. If you pipe multiple loaders, it is the result of the previous loader.
  // A loader can access some more stuff via the this object. see spec
  var javascript = coffee.compile(coffeescriptSource, { // compile
    filename: this.filenames[0], // we pass the filename for better error reporting
    debug: this.debug // we pass the "debug" option, to compile debuggable, if the user choose to
  });
  return javascript; // A sync loader can just return the result. see spec for async loaders
}
```

Now it's possible to require coffee-script files, by specifying our loader:

``` javascript
require("coffee!./file.coffee");
```

Note that a module named "coffee-loader" is matched by "coffee" as loader. See documentation.

But we want it to be supported without prefixing the loader. We can configure that in the webpack options.

``` javascript
{
  loaders: [
    {
      test: /\.coffee$/, // if a file matches the RegExp
      loader: "coffee"   // apply this loader by default
    }
  ]
}
```

### Summary

Though loaders you extend the compiler to your wishes. Loaders can do a very wide range of stuff.

There are many loaders included that makes webpack support many stuff. See a list of [[Loaders]].

## Step 6: Understanding loaders used in our example

We already use some of webpack's integrated loaders:

* `coffee-loader`
* `script-loader`
* `less-loader`
* `css-loader`
* maybe `file-loader`

#### `coffee-loader`

Because we have coffee-script files.

The loader is very simple and just compiles the coffee-script to javascript.

#### `script-loader`

For the jquery library.

The loader is also very simple and just executes a javascript source in global context, like it would happen with a `<script>` tag. It is intended for libraries which do not support a module pattern. No `require`, etc. is parsed in the library. The source is included AS IS. It even will not be minimized by webpack.

#### `less-loader`

`.less` files are piped through the `less-loader` and the result is passed to the `css-loader`.

Less is compiled to CSS.

#### `css-loader`

Used for the compiled `.less` file (or for `.css` files, if we would require any).

This loader do some important stuff. It parses the css and extract external references. Found references are required and loaded with the `file-loader`. So all references are relative to the stylesheet and some magic happens with the `file-loader`. Finally the css is minimized if the user choose to do that.

#### `file-loader`

This loader is used for resources that cannot be bundled into the javascript bundle. The loader emits a file and exports the url to it. The exported url contains a unique hash of the file's content so it can be cached effective (like other bundled stuff).

It also take care of some file type specific stuff like minimizing/optimizing images.

### Summary

Loader make webpack really usable for all kinds of static resources. The integrated loaders take care of many stuff required for good web apps.

## Step 7: webpack options

``` javascript
// webpackOptions.js
module.exports = { // Export webpack options
  // Add your options here...
}
```

Let webpack use the options file.

``` text
webpack app.coffee bundle.js --options webpackOptions.js
```

### Summary

We are now able to add some options to webpack.

## Step 8: Figure out by yourself

This is the end of the tutorial. Feel free to figure out more stuff by yourself...

Try to take a look at another cool features of webpack: [Code Splitting](https://github.com/webpack/webpack#code-splitting)

Here are some more resources: 

* [Readme](https://github.com/webpack/webpack) - The webpack readme / documentation
* [[Home]] - The webpack wiki
* [Examples](https://github.com/webpack/webpack/tree/master/examples) - Small simple examples including resulting bundle
* [Example web app](http://webpack.github.com/example-app/) - A complete web app as example trying to showcase as many features as possible.