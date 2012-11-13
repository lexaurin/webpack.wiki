debug mode in FF is affected by http://code.google.com/p/fbug/issues/detail?id=2198

# Refactoring to OO Design

``` text
type Source {
  source() -> String | Buffer;
  map() -> SourceMap?;
  origins() -> Map<String, Source>;
}

type Module {
  identifier() -> String;
  source() -> Source;
  requires() -> Require[];
  asyncs() -> Async[];
  id() -> Number?;
  setId(id: Number) -> void;
  chunks() -> Chunk[];
  addChunk(chunk: Chunk) -> void;
}

abstract class AbstractModule extends Module {
  // id() returns the real id
  // setId() sets the real id
  // chunks() returns the chunks array
  // addChunk() add one chunk to the array
}

class NormalModule extends AbstractModule {
  // identifer() returns the request
  // source() returns final source
}

class ContextModule extends AbstractModule {
  // identifier() returns the request incl "recursive" and "regexp"
  // source() returns the context module code
}

class Require {
  request() -> String; // returns the request
  module() -> Module;
  setModule(module: Module) -> void;
}

class Async {
  name() -> String?;
  requires() -> Require[];
  asyncs() -> Async[];
  chunk() -> Chunk;
  setChunk(chunk: Chunk) -> void;
}

type Chunk {
  name() -> String;
  modules() -> Module[];
  addModule(module: Module) -> void;
  id() -> Number?;
  setId(id: Number) -> void;
  parents() -> Chunk[];
  addParent(chunk: Chunk) -> void;
}

type CompilationProcess {
  module() -> Module; // returns the entry module
  module(identifer: String) -> Module?; // returns the module if found
  processEntry(context: String, request: String) -> void;
  createChunks() -> void;
  removeObsoleteModuleFromChunks() -> void;
  flagObsoleteChunks() -> void;
  mergeChunks() -> void;
  applyFastModuleIds() -> void;
  applyOptimizedModuleIds() -> void;
  applyFastChunkIds() -> void;
  applyOptimizedChunkIds() -> void;

  protected ensureModule(context: String, request: String, reason: ModuleReason, callback: (err, Module)) -> void;
  protected ensureContextModule(context: String, request: String, reason: ModuleReason, callback: (err, Module)) -> void;
  
}

```
