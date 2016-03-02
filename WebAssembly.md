WebAssembly is a new binary format for executing code on the web. The overall plan is

 * Once browsers support WebAssembly, that will allow much faster start times (small download, much faster parsing) for Emscripten projects.
 * Emscripten will support compiling to WebAssembly with a compiler flag, so it'll be easy for projects to switch between WebAssembly and the current asm.js mode.
 * [Binaryen](https://github.com/WebAssembly/binaryen) is a new C++ library for WebAssembly that will help Emscripten in this area. It's being written as a separate project so others can use it too.

For more background, see

 * [these slides](https://kripken.github.io/talks/wasm.html) and
 * [this blogpost](https://hacks.mozilla.org/2015/12/compiling-to-webassembly-its-happening/).

# Testing WebAssembly now

## Setup

You need to get [Binaryen](https://github.com/WebAssembly/binaryen). Build it according to the instructions there.

(When things get more stable, we'll bundle Binaryen into Emscripten, so you won't need to do this; but right now, things are changing fast.)

## Current asm.js backend + Binaryen's asm2wasm

Build with `-s BINARYEN=1`, and make sure your `~/.emscripten` file has `BINARYEN_ROOT = '..'`, where you place the full path to Binaryen's top directory. That will make `emcc/em++` use Binaryen to compile the Emscripten asm.js output to WebAssembly, and also emcc will include wasm.js to run that WebAssembly for you when you run the program. 

This is in an interpreter, so it is slow and just for testing purposes for now, but it is useful for us to make sure that Emscripten is ready for WebAssembly when browsers are. And you can also use it to check if your codebase works (but at this early stage, expect changes in WebAssembly, so breakage will happen).

This option should mostly just work now, it passes the test suite. However, as already mentioned it will only really be useful once browsers can run the code at full speed. But once that happens, this same option will be used, and the exact same builds should work - the only difference is the build will detect native browser support for WebAssembly, and use that instead of the interpreter.

## New WebAssembly backend + Binaryen's s2wasm

The new LLVM backend being developed for WebAssembly is not yet ready, but you can already test it! Compile this program:

````
#include <emscripten.h>
int main() {
  EM_ASM({
    Module.print("hello, world!");
  });
}
````

with this command (make sure to use Emscripten 1.35.14 or later):

````
EMCC_WASM_BACKEND=1 emcc file.cpp -o file.js -s BINARYEN=1 -O1 -s ONLY_MY_CODE=1
````

The two extra options at the end are needed to work around current limitations of the WebAssembly backend itself. Those limitations are also why we can’t call printf in this “hello world” program. But support for Emscripten’s EM_ASM (a simple way to execute JavaScript from compiled C and C++) is already in place, so when main() is called it will run that JavaScript and the program will emit “hello, world!”.

That program might seem a little silly, as it’s not using much codegen from LLVM itself. Consider this, then:

````
#include <emscripten.h>
int main() {
  int *x = (int*)8;
  *x = 123;
  EM_ASM({
    Module.print("hello, world " + HEAP32[8>>2] + "!");
  });
}
````

That stores the number “123” to address 8 in memory, then reads it from memory in JavaScript and prints it, showing “hello, world 123!” That verifies that the backend is emitting a proper store to memory.

When using the WebAssembly backend in this manner, you do not actually need Emscripten's asm.js backend, which means you don't need Emscripten's "fastcomp" fork of LLVM. Instead you can use "vanilla" LLVM (that is, pure upstream LLVM, with no Emscripten additions). When doing so, you do not need the `EMCC_WASM_BACKEND=1` env var, as `emcc` will detect the lack of the asm.js backend. However, you can still set it (and it's a little faster, since it avoids the check).