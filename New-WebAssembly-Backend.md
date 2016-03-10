The new WebAssembly backend in LLVM is not yet ready, but you can already test it! Compile this program:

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