# Changelog

## Version 0.6

* internal: resolving logic moved into [enhanced-resolve](https://github.com/webpack/enhanced-resolve).
* internal: moved loaders logic into [enhanced-require](https://github.com/webpack/enhanced-require).
* API: removed `require-polyfill`, use [enhanced-require](https://github.com/webpack/enhanced-require).
* API: removed deprecated `script-src-prefix`.
* API: removed deprecated direct compile into output, overwrite `emitFile`.
* API: parameter `options` is not longer optional.
* API: added `loader.seperable` (see [spec](https://github.com/webpack/webpack/wiki/Loader-Specification)).
* API: `loaderContext.resolve` is now async, even in sync mode.
* API: added `loaderContext.resolve.sync` as sync version.