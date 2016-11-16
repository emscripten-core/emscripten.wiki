By default `emcc` creates a combination of JS files and WebAssembly, where the JS loads the WebAssembly which contains the compiled code. There is also progress towards an option to emit standalone WebAssembly files, which is detailed here.

**Status: This is all a work in progress! Things will change and break.**

# Overview

This approach to creating a standalone WebAssembly module is based on Emscripten's [side module](https://github.com/kripken/emscripten/wiki/Linking) concept. A side module makes sense here, since it is a form of shared library, and does not link in system libraries automatically, etc. - it is a self-contained compilation output.

# Usage

Currently you need the `linking` branch in `binaryen`, and `binaryen-linking` branches in the `emscripten` and `emscripten-fastcomp` repos (no change needed for the clang repo).

Build with
````
emcc -s WASM=1 -s SIDE_MODULE=1 -o target.js
````

That still emits a `.js` file, but it contains the WebAssembly side module. This should be changed, obviously, but it's not clear yet what suffix to use here (see below).

To use a side module, see `loadWebAssemblyModule` in [`src/runtime.js`](https://github.com/kripken/emscripten/blob/binaryen-linking/src/runtime.js#L352) for some example loading code. An explanation of how that works is next.

# Details
 
 * Currently the emitted file is a tiny wrapper around a regular WebAssembly module: it adds 4 bytes for a magic number (saying `\0wso`, for "wasm shared object"), then 8 bytes for the space needed for the module's memory segments, then 8 bytes for the space needed for the table segments, then the wasm module itself. We need this since we need to create the room for both those memory segments and table segments in the memory and table *before* we load the module.
 * The module should import `env.memoryBase` and use that as where to place memory segments, and `env.tableBase` for table segments. The JS loader ensures there is room there.
 * `env.memory` is the imported memory, `env.table` the imported table.
 * The module should import `env.STACKTOP` which will point to the start of the stack (each module has its own stack). `STACK_MAX` is the highest location on the stack. TODO: rename these?
 * If the module has any code it needs to run for initialization (relocations, global constructors, etc.) then it can export a `__start_module`. The loader calls that after creating the module. (Note: we can't use the WebAssembly `start` method due to reentrancy issues.)