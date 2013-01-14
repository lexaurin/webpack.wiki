# Plugins

## node/NodeEnvironment

Configure the Compiler to use node.js as compilation environment.
This means files are emitted with `fs.writeFile`. Stuff is resolved with `fs.stat` and `fs.readFile`. `child_process.fork` is used to execute building in another process.

* `outputPath` (string): Output directory
* `resolveOptions` (Object): Options for the resolving

## JsonpTemplatePlugin

Format the resulting source to use jsonp to load chunks.

* `options` (Object): Options

``` javascript
{
	publicPath: "", // default
	// load chunk under this path
	
	filename: "bundle.js", // default
	// filename of the initial chunk
	
	chunkFilename: "[id].bundle.js", // default: "[id]." + filename
	// filenames of the additional chunks
	// [id] is replaced with the chunk id
	
	// publicPath, filename and chunkFilename
	// [hash] is replaced with the hash of the bundle
	
	jsonpFunction: "webpackJsonp" // default
	// name of the jsonp function
}
```

## FunctionModulePlugin

Output every module as function.

* `context` (string): path as root for path shortening
* `options` (Object): options, also passed to DependencyTemplates

``` javascript
{
	pathinfo: true, // default: false
	// prints info about paths that are replaced by ids
}
```

## SingleEntryPlugin

Configure the Compiler to start at a specified entry point. The entry point is a single normal module. The exports of this module are returned from the bundle.

* `context` (string): path to which `entry` is resolved
* `entry` (string): a require expression resolving to a single normal module.

## dependencies/CommonJsPlugin

Adds support for `require(xyz)` and `require.resolve(xyz)`.

No arguments.

## dependencies/AMDPlugin

Adds support for AMD-style modules with `define` and `require`.

No arguments.

## dependencies/RequireEnsurePlugin

Adds support for `require.ensure`.

No arguments.

## node/NodeSourcePlugin

Adds bindings for `process` and `module` emulation the node.js APIs.

No arguments.

## optimize/RemoveParentModulesPlugin

Remove modules which are included in every parent of a chunk for the child chunk.

No arguments.

## optimize/RemoveEmptyChunksPlugin

Remove chunks which do not contain any module.

No arguments.

## optimize/LimitChunkCountPlugin

Remove one chunk by heuristic if the chunk count is greater then the `maxChunks` option. If a chunk is removed, it restarts the optimize phase. Entry chunks are not removed.

* `options` (Object): options

``` javascript
{
	maxChunks: 1, // default: undefined, min: 1
	// Maximum allowed chunk count
	
	chunkOverhead: 10000, // default
	// Overhead in bytes for a chunk
	// The default is so high because latency is considered
	
	entryChunkMultiplicator: 10 // default
	// Multiplicator for every module in a entry chunk
	// Modules in the entry chunks are worse than in additional chunks,
	//  because they affect the initial loading time
}
```

---

## Planned plugins

## EvalDevToolModulePlugin

Use `@ sourceURL` and `eval` to support debugging modules.
