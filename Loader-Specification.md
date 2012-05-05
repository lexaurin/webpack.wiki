# Loader Specification

## require syntax

``` javascript
require("file.js"); // no loader used
require("loaderA!file.js"); // "loaderA" is used
require("loader3!loader2!first-loader!file.js"); 
     // file.js is process by first-loader, loader2 and loader3 in this order
require("file.jade"); // some configured ext automatically use loaders
require("!file.jade"); // this can be overwritten by a leading "!"
require("./myloader!loaderA/folder/abc!file.js"); // files and folders possible
```

## resolve

loader "xyz" resolve to the package "xyz-vendor-web-loader", "xyz-vendor-loader", "xyz-web-loader", "xyz-loader", "xyz". And "./abc" resolve to the file "abc", "abc.vendor-web-loader.js", "abc.vendor-loader.js", "abc.web-loader.js", "abc.loader.js".