# Static Linking

Emscripten currently has support for static linking, using `emlink.py`. emlink takes two compiled codebases and generates a combined codebase. This is very similar to static linking in general, but different in some ways, because we are linking JavaScript here, and specifically asm.js modules of code. A general overview of using emlink is as follows:

* Compile one codebase using `-s MAIN_MODULE=1`, this is the "main module" (see below).
* Compile another codebase using `-s SIDE_MODULE=1`, this is the "side module".
* Link them using `emlink.py main.js side.js output.js`

It is important to note that static linking of JS using emlink generates **suboptimal** results. The best results will always be achieved when building all the code into one big bitcode file and compiling that as a whole into JavaScript, because that allows whole-program optimizations that can be very important. Static linking can be useful during development, however: if you just modify a small part of your project and want to rebuild it, linking the changed part (that you just compiled again) with the rest of the code (that is unchanged) will be far faster than rebuilding the whole thing. For example, building Bullet from bitcode to JS takes over 10 seconds, but linking Bullet statically takes less than half a second.

## Linkable modules

Code that is intended to be linked is called a "linkable module". There are two kinds, main modules and side modules. We can only link a main module with a side module, and no other combination. The output of linking is another main module (which can then be linked with another side module and so forth).

### Main modules

Main modules are code that is runnable. If it still has missing symbols (that will be linked in), then it will fail when it tries to use them, of course, but otherwise it is usable. Main modules do not have any special relocation information embedded in them, they are very similar to normal Emscripten-generated code. The main difference is that some optimizations are disabled when building them, for example full dead-code elimination (which could remove things the other code to be linked would need) and function name minification (which would prevent linking from identifying which functions to link to what).

### Side modules

Side modules are code that is only intended to be linked to a main module, it cannot be run by itself. It contains relocation information, which allows us to place its globals and function pointers into the proper places during linking. Side modules disable linking of standard libraries (libc, libc++, etc.), they expect those to be present in the main module they will be linked with. Finally, side modules, like main modules, disable some optimizations that enable linking to work.

## Workflow

A good use case for static linking is a large codebase that you are working on, but only modifying a small number of files, and want to rapidly iterate and not wait for entire builds. A recommended workflow for that is as follows:

* Put the bulk of the project, that is not changing all the time, into the main module. That means compiling the bitcode for those files into JS using `-s MAIN_MODULE=1 -o main.js`. This generates a JS file that you will later link against.
* Put the rest of the project, the small part you are compiling a lot, into the side module. That means compiling the bitcode for its files into JS using `-s SIDE_MODULE=1 -o side.js`.
* Every time you do an iteration after changing some of those files, you rebuild the side module sources into a new build of the side module.
* Run `emlink.py main.js side.js all.js`, which links the modules and generates all.js.
* Use all.js in the same way as you would use a full rebuild of the whole project.

## Issues

force stdlibs

# Other use cases (not yet implemented)

## Static linking on the client

This allows caching of libraries on the client, and linking them with code that is sent from the server that updates less frequently (and the result is then cached too).

We can almost do this using the current static linking code. But we would need to convert a little python code to JS, and would need to consider what to do with minification.

## Dynamic code loading on the client

dlopen, dlsym, etc. This is needed for things like Python loading modules are runtime, etc.

# Order of importance

Open for debate, tentatively:

* Dynamic code loading
* Static linking on the server
* Static linking on the client

# Approaches

## Static linking

Can be done on client and server with C++ code. We should write a fast asm.js parser/unparser (and compile it to JS on the client). As a side benefit, the parser can be used in our JS optimizer passes.

The parser would ASTify the modules, then cleverly merge them together, adjusting colliding names, relocating global constants and function tables, and adjusting function table sizes.

We only merge the asm.js modules. The main file has all the JS library and shell, other code is just an asm.js module and nothing more.

This approach gives us one final merged asm.js module, which can then run at maximal speed.

## Dynamic linking

We can do something similar to the old approach we had, that is still in the codebase (but deprecated - see old_shared_libs for where it still works). Basically, make shared libs slower in that they have named globals, relocation offsets in each function pointer use.

Perhaps instead of named globals, we could move some of the linker responsibility to the runtime - output the indexed globals structure and rewrite the module after patching the offsets at load.

We would need to add logic to call a function pointer from another asm.js module, through trampolines.

