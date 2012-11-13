debug mode in FF is affected by http://code.google.com/p/fbug/issues/detail?id=2198

# Refactoring to OO Design

``` text
type Source {
  source() -> String | Buffer;
  map() -> SourceMap?;
  origins() -> Map<String, Source>;
}

type Module extends DependenciesBlock {
  identifier() -> String;
  build(compilationProcess: CompilationProcess, callback: (err) -> void) -> void;
  source(template: ModuleTemplate, templateParams: Object) -> Source;
  size() -> Number; // approximate size of module

  reasons() -> ModuleReason[];
  addReason(reason: ModuleReason) -> void;
  id() -> Number?;
  setId(id: Number) -> void;
  chunks() -> Chunk[];
  addChunk(chunk: Chunk) -> void;
}

abstract class AbstractModule extends Module {
  // reasons() returns the reasonsarray
  // addReason() add one reason to the array
  // id() returns the real id
  // setId() sets the real id
  // chunks() returns the chunks array
  // addChunk() add one chunk to the array
  // dependencies() return the dependencies array
  // blocks() return the blocks array

  protected addRequire(request: String) -> void;
  protected addContext(request: String, subdirs: Boolean, regExp: String) -> void;
  protected addBlock(block: AsyncDependenciesBlock) -> void;
}

class NormalModule extends AbstractModule {
  // identifer() returns the request
  // source() returns final source
  // size() returns approximate size
}

class ContextModule extends AbstractModule {
  // identifier() returns the request incl "recursive" and "regexp"
  // source() returns the context module code
  // size() returns approximate size
}

abstract Dependency {
  module() -> Module;
  setModule(module: Module) -> void;
  isEqual(other: Dependency) -> Boolean;
  resolve(context: String, callback: (err, result: ResolvedDependency)) -> void
}

class Require extends Dependency {
  request() -> String; // returns the request
}

class Context extends Dependency {
  request() -> String; // returns the request
  includeSubdirectories() -> Boolean;
  regExp() -> String;
}

type DependenciesBlock {
  dependencies() -> Dependency[];
  blocks() -> AsyncDependenciesBlock[];
}

class DependenciesResolver {
  new(block: DependenciesBlock);
  resolve(context: String, callback: () -> void) -> void;
  get(dep: Dependency) -> ResolvedDependency | Error;
}

type ResolvedDependency {
  identifier() -> String;
  reason() -> ModuleReason;
  createModule() -> Module;
}

class AsyncDependenciesBlock extends DependenciesBlock {
  name() -> String?;
  chunk() -> Chunk;
  setChunk(chunk: Chunk) -> void;

  class Builder {
    new(name: String);
    addRequire(request: String) -> void;
    addContext(request: String, subdirs: Boolean, regExp: String) -> void;
    addBlock(block: AsyncDependenciesBlock) -> void;
  }
}

class Chunk {
  name() -> String;
  source(template: ChunkTemplate, templateParams: Object) -> Source;
  modules() -> Module[];
  addModule(module: Module) -> void;
  id() -> Number?;
  setId(id: Number) -> void;
  parents() -> Chunk[];
  addParent(chunk: Chunk) -> void;
}

type CompilationProcess {
  module() -> Module; // returns the entry module
  chunks() -> Chunk[]; // return the chunks array

  processEntryModule(context: String, request: String) -> void; // 1.
  createChunks() -> void; // 2.
  removeObsoleteModulesFromChunks() -> void; // 3.
  removeObsoleteChunks() -> void; // 4.
  mergeChunks() -> void; // 5.
  applyFastModuleIds() -> void; // 6.
  applyOptimizedModuleIds() -> void; // 6.
  applyFastChunkIds() -> void; // 7.
  applyOptimizedChunkIds() -> void; // 7.

  protected hasModule(identifier: String) -> Boolean;
  protected addModule(identifier: String, module: Module) -> void;
  protected buildModule(module: Module, callback: (err) -> void) -> void;
  protected processModuleDependencies(module: Module, callback: (err) -> void) -> void;
}

class Webpack {
  new(options: Object);
  static applyDefaultOptions(options: Object) -> void;
  watch(callback: (err, stats: Stats) -> void) -> void;
  run(callback: (err: stats: Stats) -> void) -> CompilationProcess;
}

webpack(context, module, options, callback) {
  options.context = context;
  options.entry = module;
  Webpack.applyDefaultOptions(options);
  var wp = new Webpack(options);
  if(options.watch) wp.watch(callback);
  else wp.run(callback);
}
```