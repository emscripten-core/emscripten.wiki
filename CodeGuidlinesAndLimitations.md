
Emscripten can work with pretty much any C/C++ code. However, it might be useful to know what types of code Emscripten compiles better than others, if you are rewriting part of the code you will be compiling.

## Code that CANNOT be compiled

These issues are fundamental difficulties. We can get around them by emulation in theory, but it would be very slow.

* Code that is multithreaded and uses shared state. JS has threads - web workers - but they cannot share state, instead they pass messages.
* Nonportable code that relies on endianness is problematic. It can work with USE_TYPED_ARRAYS=2, but it will not be portable!
* Nonportable code that relies on x86 alignment behavior. X86 allows unaligned reads and writes (so you can read a 16-bit value from a non-even address, i.e., which is only 8-bit aligned address, for example), but other archs do not: ARM will raise SIGILL, and when emscripten generates JS you will get undefined behavior in this case. (If you build your code with `SAFE_HEAP=1` then you will get a clear runtime exception, see [[Debugging]]. Note: There is also a code generation mode, UNALIGNED_MEMORY, which can support unaligned code like this - but it is very slow.)
* Nonportable code that uses low-level features of the native environment, like native stack manipulation (e.g. in conjunction with setjmp/longjmp. We support normal setjmp/longjmp, but not with stack replacing etc.).
* Nonstandard struct packing (using things like `#pragma pack`) might work, but have not really been tested. We know that running a fuzzer that uses them can find problems.

### Function pointer issues

There are two general issues with function pointers:

1. clang generates different code for C and C++ calls when a structure is passed **by value**. The two formats are incompatible in how we generate code in emscripten, but each is compatible with itself. You should see a warning during compilation about this, and the workaround is to either not mix C and C++ in that location (just renaming a `.c` file to `.cpp` for example) or to pass the structure by reference. (More specifically, one convention is `struct byval` and the other is `field a, field b`.)
2. In asm.js mode, there is an additional concern, with function tables. Without asm.js, all function pointers use a single table, but in asm.js each function pointer type has its own table (this allows the JS engine to know the exact type of each function pointer call, and optimize those calls much better than normally). As a consequence though, if you have a function that is say `int (int)` (return int, receive int) and you cast it to `void (int)` (no return, receive int), then the function pointer call will fail because we are looking in the wrong table. This is undefined behavior in C in any case, so it is recommended to refactor code to avoid this type of situation. You should see compilation warnings about these things.

For the second issue, let's look at an example:

    #include <stdio.h>

    typedef void(*voidReturnType)(const char *);

    void voidReturn(const char *message) {
        printf( "voidReturn: %s\n", message );
    }

    int intReturn(const char *message) {
        printf( "intReturn: %s\n", message );
        return 1;
    }

    void voidReturnNoParam() {
        printf( "voidReturnNoParam:\n" );
    }

    void callFunctions(const voidReturnType * funcs, size_t size) {
        size_t current = 0;
        while (current < size) {
            funcs[current]("hello world");
            current++;
        }
    }

    int main() {
        voidReturnType functionList[3];

        functionList[0] = voidReturn;
        functionList[1] = (voidReturnType)intReturn;         // This will break
        functionList[2] = (voidReturnType)voidReturnNoParam; // This will break
    
        callFunctions(functionList, 3);
    }


This will compile just fine when compiled to machine code. You can try it by sving the code as `main.c` and executing: `cc main.c` and then `./a.out`. You'll see this output:

    voidReturn: hello world
    intReturn: hello world
    voidReturnNoParam:

However, this will break in Emscripten. You can compile this on your own by saving this code as `main.c` and executing: `emcc -O1 -s ASM_JS=1  main.c -o main.html`. Then load it into your browser. It will break. To see why, let's look at the html source. You should be able to find this section:

      var FUNCTION_TABLE_vi = [b0,b0,b0,b0,b0,b0,_voidReturn,b0];
      var FUNCTION_TABLE_ii = [b1,b1,_intReturn,b1,b1,b1,b1,b1];
      var FUNCTION_TABLE_iii = [b2,b2,b2,b2,b2,b2,b2,b2];
      var FUNCTION_TABLE_v = [b3,b3,b3,b3,_voidReturnNoParam,b3,b3,b3];

*Note: Because we are compiling using `-O1` the function names aren't mangled and we can see there are different function tables categorized by the signature of the function.*

When Emscripten-generated code executes a function, it will look up the function in the table based on its signature and execute it. In our `callFunctions()` method we are passed a list of functions of the signature `vi` and for that reason, `FUNCTION_TABLE_vi` is the table used to find them. It doesn't matter that in `main()` we've added compatible functions to `functionList`. They will not be found because their signature is different.

There are two ways to fix this.

The first is to cast the function pointer back to its original signature just before calling it.

    void callFunctions(const voidReturnType * funcs, size_t size) {
        size_t current = 0;
        while (current < size) {
            if ( current == 1 ) {
                ((intReturnType)funcs[current])("hello world"); // Special-case cast
            } else {
                funcs[current]("hello world");
            }
            current++;
        }
    }

This requires the receiver of the table to have special knowledge about what is in the list (you can see this in the special case for index `1` in the while loop). Additionally, `emcc` will continue to complain about the original cast taking place in `main()` when adding the function to `functionList[1]`.

A second (and better) solution is to make an adapter function which calls the original function and to place the *adapter* in the list.

    void voidReturnNoParamAdapter(const char *message) {
        voidReturnNoParam();
    }

    int main() {
        voidReturnType functionList[3];

        functionList[0] = voidReturn;
        functionList[1] = (voidReturnType)intReturn; // Fixed in callFunctions
        functionList[2] = voidReturnNoParamAdapter; // Fixed by Adapter
    
        callFunctions(functionList, 3);
    }

Here, we've made a function `voidReturnNoParamAdapter()` and added that to `functionList[2]`.

## Code that DOES compile, but might be slower than expected

None of the issues here is a showstopper, but they might be slower than you expect. You probably don't need to worry about this stuff, but it might be useful to know about it.

* 64-bit ints. Bitwise operations on these are reasonable, but math (+, -, *, /) is emulated, very slowly. JavaScript does not have native 64-bit ints so this is unavoidable.
* 32-bit multiplication that needs all 64 bits of precision must be emulated like 64-bit integer math (JS doubles work fine up to ~52 bits). By default precise 32-bit multiplication is off as it makes a lot of common 32-bit code very slow, but if you need it you can enable it with `-s PRECISE_I32_MUL=1`, see `src/settings.js` for more.
* 32-bit floats will end up as 64-bit doubles in JS engines. That means they might be a little slower than expected, depending on your CPU.
* memcpy/memset works, but JS engines don't optimize it very well. Native code will use SIMD on this, JS engines will not - yet.
* Structures/classes. Unlike simple variables, they are not yet nativized in Emscripten, which adds some overhead. Inner loops that do property accesses, for example, might be rewritten to avoid this.
* Exceptions. In JS such code generally makes the JS engine turn off various optimizations. For that reason exceptions are turned off by default in `-O1` and above (to re-enable them, run emcc with `-s DISABLE_EXCEPTION_CATCHING=0`).

## Code that MIGHT be useful to avoid

Avoiding these kinds of code might be nice to do, to prevent warnings and to enable additional optimizations. But unless it is very easy for you to avoid them, just ignore this section.

* Unions. These will trigger SAFE_HEAP warnings (like valgrind), and make the QUANTUM_SIZE=1 optimization impossible.
* Bitfields. Also SAFE_HEAP warnings.
* Reusing memory, that is, using the same allocated block of memory once for one kind of object, later for another. This prevents the QUANTUM_SIZE=1 optimization.

