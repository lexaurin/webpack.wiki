# Comparison

<table>
 <tr>
  <th>
	Feature
  </th>
  <th>
	webpack/<br/>webpack
  </th>
  <th>
	jrburke/<br/>requirejs
  </th>
  <th>
	substack/<br/>node-<br/>browserify
  </th>
  <th>
	google/<br/>module-<br/>server
  </th>
 </tr>

 <tr>
  <td>
	sync <code>require</code>
  </td>
  <td>
	yes
  </td>
  <td>
	only wrapped
  </td>
  <td>
	yes
  </td>
  <td>
	yes?
  </td>
 </tr>

 <tr>
  <td>
	sync <code>require.resolve</code>
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
  <td>
	no?
  </td>
 </tr>

 <tr>
  <td>
	<code>define</code>
  </td>
  <td>
	yes
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
 </tr>

 <tr>
  <td>
	async <code>require</code>
  </td>
  <td>
	yes
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
 </tr>

 <tr>
  <td>
	single bundle
  </td>
  <td>
	yes
  </td>
  <td>
	yes
  </td>
  <td>
	yes
  </td>
  <td>
	no?
  </td>
 </tr>

 <tr>
  <td>
	load each file seperate
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	no
  </td>
 </tr>

 <tr>
  <td>
	multiple bundles, Code Splitting
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
 </tr>

 <tr>
  <td>
	indirect require
	<code>var r = require; r("./file");</code>
  </td>
  <td>
	in directory
  </td>
  <td>
	yes*
  </td>
  <td>
	no
  </td>
  <td>
	?
  </td>
 </tr>

 <tr>
  <td>
	concat in require
	<code>require("./fi" + "le")</code>
  </td>
  <td>
	yes
  </td>
  <td>
	yes*
  </td>
  <td>
	no
  </td>
  <td>
	?
  </td>
 </tr>

 <tr>
  <td>
	variables in require (local)
	<code>require("./templates/"+template)</code>
  </td>
  <td>
	yes, complete directory included
  </td>
  <td>
	yes*
  </td>
  <td>
	no
  </td>
  <td>
	?
  </td>
 </tr>

 <tr>
  <td>
	variables in require (global)
	<code>require(moduleName)</code>
  </td>
  <td>
	no
  </td>
  <td>
	yes*
  </td>
  <td>
	no
  </td>
  <td>
	?
  </td>
 </tr>

 <tr>
  <td>
	requirable files
  </td>
  <td>
	filesystem
  </td>
  <td>
	web
  </td>
  <td>
	filesystem
  </td>
  <td>
	filesystem
  </td>
 </tr>

 <tr>
  <td>
	plugins
  </td>
  <td>
	no
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
 </tr>

 <tr>
  <td>
	loaders
  </td>
  <td>
	yes
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	no
  </td>
 </tr>

 <tr>
  <td>
	watch mode
  </td>
  <td>
	yes
  </td>
  <td>
	not needed
  </td>
  <td>
	yes
  </td>
  <td>
	not needed?
  </td>
 </tr>

 <tr>
  <td>
	debug support
  </td>
  <td>
	sourceURL
  </td>
  <td>
	not needed*
  </td>
  <td>
	sourceURL
  </td>
  <td>
	sourceMap
  </td>
 </tr>

 <tr>
  <td>
	node buildin libs
	<code>require("path");</code>
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
 </tr>

 <tr>
  <td>
	<code>process</code> polyfill
  </td>
  <td>
	yes, on demand
  </td>
  <td>
	no
  </td>
  <td>
	yes, ever
  </td>
  <td>
	no
  </td>
 </tr>

 <tr>
  <td>
	<code>global</code> to <code>window</code> mapping
  </td>
  <td>
	yes
  </td>
  <td>
	no
  </td>
  <td>
	no
  </td>
  <td>
	yes?
  </td>
 </tr>

 <tr>
  <td>
	node browser replacements
  </td>
  <td>
	<code>web_modules</code> and <code>.web.js</code><br />
	by alias config option
  </td>
  <td>
	by alias config option
  </td>
  <td>
	by alias config option
  </td>
  <td>
  </td>
 </tr>

 <tr>
  <td>
	minimizing
  </td>
  <td>
	uglify
  </td>
  <td>
	uglify or closure compiler
  </td>
  <td>
	no
  </td>
  <td>
	closure compiler
  </td>
 </tr>

 <tr>
  <td>
	Size of empty file bundled (minimized)
  </td>
  <td>
	308
  </td>
  <td>
	14486
  </td>
  <td>
	4539
  </td>
  <td>
	
  </td>
 </tr>
</table>

* * if not bundled (which means "no" for production)
* ? not sure about it (may an expert can help)