The original emscripten compiler was written in JavaScript, which was very useful for quickly prototyping new ideas during development of the various new methods needed for effective compilation to JavaScript (the relooper, longjmp tricks, C++ exceptions in JS, etc.). It is also quite stable at this point and generates very good code. However, it has a few downsides:

 * Compiler speed. The generated code is fast, but generating the code is not so fast. Especially with full optimizations on, builds can be quite slow. This is not an issue for tens of thousands of lines of code, and is annoying but not horrible for hundreds of thousands, but it a serious problems for millions.
 * LLVM backends integrate more closely with LLVM, and can leverage LLVM's internal code analysis and optimization. The original compiler just parses LLVM bitcode externally, so it cannot benefit from internal capabilities of LLVM.
 * An upstream LLVM backend is easier to use for people than a separate project. Compiling to JS should, as much as possible, be just another backend in a compiler.

An intern, @int3, experimented with LLVM backends during Summer 2013. Recently that work has been picked up, and the current plan is to replace the core compiler with an LLVM IR backend (same type as the CppBackend), and to rely on the PNaCl legalization passes from their ABI simplification code.

Work is going on in https://github.com/kripken/emscripten-fastcomp

To try this out:

 * Check out https://github.com/kripken/emscripten-fastcomp, which is based off of PNaCl's LLVM fork (https://chromium.googlesource.com/native_client/pnacl-llvm)
 * cd tools/
 * Check out https://chromium.googlesource.com/native_client/pnacl-clang **into "clang"** (that is clang, which we use unchanged from PNaCl).
 * Build it (go to root, mkdir build, cd build, configure and make)
 * Set it up in ~/.emscripten (as LLVM_ROOT)
 * To use the new compiler, build with `EMCC_FAST_COMPILER=1` in the env.

# Status

Many small programs run, but several core features are still missing. This is not ready for serious use yet (as of Dec 3 2013).
