# Ideas

* Only emit a warning if a module in a try block is missing.
* Default throw error on first error, option collectErrors will store errors in stats.errors and do not throw.
* Save/load cache to/from file
* Merge different chunks to reduce to number of http requests and join shared code.
 * Based on chunk probability
 * Based on maximum number of chunks
* Option for leftover chunk, which contains all shared code
* options for exporting packed code to other systems (see https://github.com/umdjs/umd)
* Duplicate code detection. detects `node_modules/a-module` and `node_modules/b-module/node_modules/a-module` has the same code and merge it (only as option, as this decrease performance)
* SourceMaps

## Option for reducing unnesseary chunk loads, better prefechting

(Loaded chunks detection)

Imaging code like this:

``` javascript
require.ensure(["a", "b", "c"], function(){});
setTimeout(function() {
  require.ensure(["b"], function() {});
}, 10000);
```

It would currently result in:

```
web.js
- 1.web.js: a, b, c
- 2.web.js: b
```

``` javascript
require.e(1, function(){});
setTimeout(function() {
  require.e(2, function() {});
}, 10000);
```

Both chunks would be loaded.

### Better option:

The compiler detects that `2` is contained in `1`. That information would be emitted into the `require.e` call.

``` javascript
require.e(1, function(){});
setTimeout(function() {
  require.e([2, 1], function() {});
}, 10000);
```

The runtime check if any chunk of the array is loaded. If not the runtime loads the first one.

The result: Only on chunk would be loaded.

But: More code in the `require.e` call. Mode code in `require.e` function (runtime).

-> It should be an option.

### Alternative option:

Emit the information to the chunk `1`:

``` javascript
webpackJsonp(1, {/*...*/}, [2]);
```

After loading that chunk `2` would also be flagged as loaded.

The result: No extra code at `require.e` call. Less extra code to the runtime.

### Summary

Second option seem to be better.