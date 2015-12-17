WebAssembly is a new binary format for executing code on the web. See [these slides](https://kripken.github.io/talks/wasm.html) for an overview, and for Emscripten's plans in this area. In general

 * Emscripten will support compiling to WebAssembly with a compiler flag, so it'll be easy for projects to switch between WebAssembly and the current asm.js mode.
 * Once browsers support WebAssembly, that will allow much faster start times (small download, much faster parsing).
 * [Binaryen](https://github.com/WebAssembly/binaryen) is a new C++ library for WebAssembly that will help Emscripten in this area. It's being written as a separate project so others can use it too.

# Testing WebAssembly now

## Current asm.js backend + Binaryen's asm2wasm

Build with `-s 'BINARYEN="..path-to-binaryen.."'`. That will make it use Binaryen to compile the Emscripten asm.js output to WebAssembly, and also emcc will include wasm.js to run that WebAssembly for you when you run the program. 

This is in an interpreter, so it is slow and just for testing purposes for now.

This option should mostly just work now, it passes the test suite. However, it will only really be useful once browsers can run the code at full speed.

## New WebAssembly backend + Binaryen's s2wasm

The new LLVM backend being developed for WebAssembly is not yet ready, but you can already test it. Compile this program:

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
emcc file.cpp -o file.js -s ‘BINARYEN=”path-to-binaryen”’ -s WASM_BACKEND=1 -O1 -s ONLY_MY_CODE=1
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