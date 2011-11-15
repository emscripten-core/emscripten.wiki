 #FAQ

## General

  * **Q.** How does this project work?

    **A.** Emscripten's strategy is to compile LLVM bytecode into JavaScript, which then allows:

      * Compiling C/C++ and other code that can be translated into LLVM, **directly** into JavaScript.
      * Compiling the C/C++ **runtimes** of other languages into JavaScript, and then running code in those other languages in an *indirect* way. This works for languages like Python and Lua.

  * **Q.** Why are you doing this?

    **A.** The web is standards-based, cross-platform, runs everywhere from PCs to iPads, and has numerous independent compatible implementations. It's arguably the best platform to develop for, for those reasons. But it could be even more developer-friendly: While JavaScript (when used well!) is an excellent language, lots of people want to code in other languages.

  * **Q.** What is the status of this project?

    **A.** The great majority of C/C++ code should work. Emscripten has been used to port a very long list of real-world codebases to JavaScript, including large projects like CPython, Poppler and Bullet. You can see some demos [here](https://github.com/kripken/emscripten/wiki).

    However, there are some limitations: [[CodeGuidlinesAndLimitations]]

  * **Q.** How is memory management done?

    **A.** You can use dlmalloc, a popular malloc implementation - it's written in C, and can be compiled into JavaScript using Emscripten (in fact it is one of our automated tests). With that, you will basically be using the same kind of memory management your C/C++ code would use normally.

    We also tested with another memory model, of multiple dynamic heaps and letting the JavaScript GC take care of freeing memory automatically. This seems to be slower, so it isn't being focused on currently.

  * **Q.** How fast will the compiled code be?

    **A.** Right now generated code is around 3-4 times slower than `gcc -O3`, however, note that there are substantial differences between benchmarks, and in some cases JS engine bugs cause significantly poorer performance. See `http://syntensity.com/static/splashpres.pdf` (slides from a SPLASH 2011 presentation) for more details. `docs/paper.pdf` also has some numbers, but they are out of date.

    To run the emscripten benchmarks yourself, do `python tests/runner.py benchmark`. You can tweak the settings in `tests/runner.py`.

  * **Q.** How big will the compiled code be?

    **A.** The effective size of the code will be about the same as native code. That is, if you gzip your code, it will be about the same size as gzipped native code. For more, see [this blog post](http://mozakai.blogspot.com/2011/11/code-size-when-compiling-to-javascript.html).

  * **Q.** What is the compiler written in?

    **A.** JavaScript. Paralleling the language we are generating code for has various benefits. For example, if we determine some expression can be known at compile time, we can do evaluate it immediately in the compiler; otherwise we can simply `JSON.stringify()` it for the generated code to solve at runtime. Also, (nice) JavaScript is cool.

  * **Q.** Isn't it better just to write JavaScript code? Why compile LLVM into JavaScript?

    **A.** By all means write new JavaScript code. Emscripten is just another option to have, and will hopefully be useful if you have a lot of C/C++ code that you don't want to rewrite from scratch. You can still write web applications normally, but Emscripten lets you integrate existing C/C++ code when useful.

  * **Q.** How does this relate to similar projects?

    **A.** There are some sort-of-similar things, for example GWT compiles Java into JavaScript, Pyjamas compiles Python into JavaScript, and there was talk of some Adobe project for compiling LLVM into ActionScript for running on Flash. I ([kripken](https://github.com/kripken)) don't know much about any of these projects though.

    You can also compare the goals of Emscripten to Google NaCl. NaCl has two main benefits: Reusing existing C/C++ code on the web, and running that code at native speed. Emscripten aims to provide the first of those two benefits, while hoping that JavaScript engines will get so fast that the second benefit will pretty much be achieved as well, and while doing so in a web-friendly way: Emscripten generates JavaScript, that runs on any browser on any platform and device.

  * **Q.** Where does Emscripten itself run?

    **A.** It's tested on Linux. In theory it should work anywhere you can get JavaScript and LLVM working (plus Python for the automatic test runner and for `emscripten.py`). Help with supporting other platforms would be very welcome.

    That's for the compiler, of course, the generated code is valid JavaScript, so it will run anywhere JavaScript can run.

  * **Q.** Is this really a compiler? Isn't it better described as a translator?

    **A.** Well, a *compiler* is usually defined as a program that transforms source code written in one programming language into another, which is what Emscripten does. A *translator* is a more specific term that is usually used for compilation between high-level languages, which isn't exactly applicable. On the other hand a *decompiler* is something that translates a low-level language to a higher-level one, so that might technically be a valid description, but it sounds odd since we aren't going back to the original language we compiled from (C/C++, most likely) but into something else (JavaScript).

  * **Q.** The name of the project sounds weird to me.

    **A.** I don't know why; it's a perfectly cromulent word!

## Using Emscripten

  * **Q.** How do I compile code?

    **A.** See [[Getting Started]].

  * **Q.** I get lots of errors building the tests.

    **A.** Some common problems are:

    * Using older versions of JavaScript engines. Always use the latest, from hg or svn.
    * Using older versions of LLVM. The recommended LLVM version is the 2.9 release. Using LLVM trunk might or might not work.
    * Typos in `~/.emscripten`.

  * **Q.** Can I compile my project using Emscripten? Do I need a new build system?

    **A.** You can in most cases very easily use your project's current build system with Emscripten. See [[Building-Projects]].

  * **Q.** My code compiles very slowly.

    **A.** Try compiling with `RELOOP = 0` in settings.js. The generated code will be less optimized, but compilation will be much faster.

  * **Q.** When I compile code that should work, I get odd errors in Emscripten about various things. I get different errors (or it works) on another machine.

    **A.** Emscripten 2.0 (and trunk as of October 2011) has a set of bundled header files. You should compile your source code with those headers to ensure that things work everywhere (otherwise, you are using your computers system headers, and results can differ). To use those headers, use `emmaken.py` instead of your normal compiler. `emmaken.py` wraps around clang (you can tell it to use another compiler as well), telling it to use the bundled headers, as well as to generate LLVM bitcode and other useful things.

  * **Q.** Why does code compiled with iostream (`cout <<`, etc.), STL (`std::string`, etc.) not work?

    **A.** C/C++ library code, like `iostream` or `std::string`, is normally linked to the native code when compiled. With Emscripten, the library code that is linked in is in `src/library*.js`, which currently has the basics of `unistd.h`, `stdio.h` and many C libraries in place, but not C++ `iostream` or STL stuff.

    It should be possible to compile an entire libc++ implementation and use that with your compiled code.

    Note that if you compile into LLVM using optimization (with llvm-gcc or clang), it may include the source of some relevant libraries into the .ll file. This is not what Emscripten intends, and results may be odd. Instead, compile without optimization, like the automatic tests do. You can run a separate `llvm-opt` pass afterwards.

  * **Q.** Code compiled on my 64-bit system doesn't run properly.

    **A.** Emscripten is meant to be used on 32-bit data. The main reason is that 64 bits are a poor fit for JavaScript: JavaScript integers are 32-bit in all major JS engines, and in the spec numbers are 64-bit doubles, which leaves only 53 bits for integer values. In other words, even the fundamental 64-bit integer type is hard to directly implement in JavaScript. It could be done through slow emulation, but Emscripten's approach is to compile to fast-running code.

    Compiling on 64-bit systems can still be done, though. Add -m32 (the automatic tests should do this, for example) when compiling the source code into .ll. You may need to install 32-bit headers on your system. You can then compile 32-bit code on a 64-bit machine. (Long term, Emscripten should bundle a complete set of headers, like an NDK - for example, the Android NDK - does.)

  * **Q.** My code fails to compile, the error includes something about inline assembly (or `{"text":"asm"}`).

    **A.** Emscripten cannot compile inline assembly code, which is CPU specific, because Emscripten is not a CPU emulator.

    Many projects have build options that generate only platform-independent code, without inline assembly. That should be used for Emscripten. For example, the following might help:

        #undef __i386__
        #undef __x86_64__

    Since when no CPU-specific `#define` exists, many projects will not generate CPU specific code. In general though, you will need to find where inline assembly is generated, and how to disable that.

  * **Q.** My SDL app doesn't work.

    **A.** There are several things that could be the problem, see the documentation inside library_sdl.js for the details. Updates are in that file as opposed to the wiki for now.

  * **Q.** How can my compiled program access files?

    **A.** Emscripten uses a virtual file system that may be preloaded with data or linked to URLs for lazy loading. See the [[Filesystem Guide]] for more details.
