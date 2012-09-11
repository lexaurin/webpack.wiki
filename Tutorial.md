# Tutorial

This is a short introduction tutorial into webpack. (or **How To Build A Amazing Web App With Webpack**)

## What Is Webpack?

webpack is a javascript module bundler, like many other (browserify, require.js, ...). But it's more than that. 

Other module bundlers take only care about your static javascript resources. Webpack can take care of all static resources.

Other module bundlers bundle your code base only into a single bundle. Webpack can emit multiple bundles which are loaded on demand.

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

### Makefile

For testing your this app, you first need to compile `app.coffee` to `app.coffee.js` and `style.less` to `style.less.css`. Than you may test the app.

## Step 1: Let's go through webpack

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

## Step 2: Let's make module

Because we go though webpack now, we can use `require` to load other modules.

We first want to split our code into model, view and controller.

We use CommonJS style modules in this example, but AMD style modules are also possible.

#### userAgentModel.coffee

``` coffeescript
module.exports = window.navigator.userAgent
```

#### userAgentView.coffee

``` coffeescript
exports.render = (ua) ->
  $("#user-agent").text ua
```

#### app.coffee

``` coffeescript
model = require "./userAgentModel.coffee"
view = require "./userAgentView.coffee"
view.render model
```

### Summary

webpack now takes care of our coffeescript files and bundle them together.

## Step 3: Add external depencencies

We use jquery in the page. But wait jquery is javascript. Should it not be a dependency which can be required?

Yes. Let's create a `jquery` web module so it can be required: 

``` coffeescript
# userAgentView.coffee
$ = require "jquery"
exports.render = (ua) ->
  $("#user-agent").text ua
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
module.exports = jQuery.noConflict(); // export it properly
```

Don't care about the `script!` prefix now. We explain it later.

#### index.html

We can remove the `jquery.min.js` script tag now, because it's in the bundle.

## Summary

All javascript stuff is now bundled.
