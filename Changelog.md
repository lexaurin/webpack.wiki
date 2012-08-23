# Changelog

## Version 0.6

* resolving logic moved into [enhanced-resolve](https://github.com/webpack/enhanced-resolve).
* moved loaders logic into [enhanced-require](https://github.com/webpack/enhanced-require).
* removed `require-polyfill`, use [enhanced-require](https://github.com/webpack/enhanced-require).
* removed deprecated `script-src-prefix`.
* removed deprecated direct compile into output, overwrite `emitFile`.
* added `loader.seperable` (see [spec](https://github.com/webpack/webpack/wiki/Loader-Specification)).
