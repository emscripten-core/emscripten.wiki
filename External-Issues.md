# Emscripten issues in browser bug trackers

**this page is sadly out of date by now**

Emscripten is on the edge of what JavaScript engines are meant to do, so we often bump into JS engine bugs. This page links to issues in browser bug trackers that are related to Emscripten.

## Firefox/SpiderMonkey

  * [Mozilla Bug 799524](https://bugzilla.mozilla.org/show_bug.cgi?id=799524) - spidermonkey throws nonexistent function errors for valid functions
  * [Mozilla Bug 738080](https://bugzilla.mozilla.org/show_bug.cgi?id=738080) - oom on MAMS
  * [Mozilla Bug 735974](https://bugzilla.mozilla.org/show_bug.cgi?id=735974) - jsmess games hang
  * [Mozilla Bug 733208](https://bugzilla.mozilla.org/show_bug.cgi?id=733208) - sql.js with inlining is slower than without
  * [Mozilla Bug 716255](https://bugzilla.mozilla.org/show_bug.cgi?id=716255) - Slowdown in large scripts with switches (affects -O0 and -O1, but not -O2)
  * [Mozilla Bug 704387](https://bugzilla.mozilla.org/show_bug.cgi?id=714369) - Removing bitshifts makes code slower
  * [Mozilla Bug 687127](https://bugzilla.mozilla.org/show_bug.cgi?id=687127) - sqlite is slow on TI
  * [Mozilla Bug 681062](https://bugzilla.mozilla.org/show_bug.cgi?id=681062) - dlmalloc is slow on SpiderMonkey
  * [Mozilla Bug 610296](https://bugzilla.mozilla.org/show_bug.cgi?id=610296) - Code in a closure is slower.

## Chrome/V8

  * [V8 issue 2459](http://code.google.com/p/v8/issues/detail?id=2459) - 32767 variables limit
  * [Chromium issue 138454](https://code.google.com/p/chromium/issues/detail?id=138454) - Music pauses and resumes unexpectedly during CPU load
  * [V8 issue 2223](http://code.google.com/p/v8/issues/detail?id=2223) - skinning is 15x slower in Chrome than Firefox
  * [Chromium issue 124926](http://code.google.com/p/chromium/issues/detail?id=124926&thanks=124926&ts=1335309948) - Chrome fails to load ogg files through BlobBuilder (so we have no audio in SDL)
  * [V8 issue 2097](http://code.google.com/p/v8/issues/detail?id=2097) - sha1 is 10x slower in Chrome than Firefox
  * [V8 issue 1986](http://code.google.com/p/v8/issues/detail?id=1986) - sql.js benchmark fails on out of memory
  * [V8 issue 1895](http://code.google.com/p/v8/issues/detail?id=1895) - Node.js/Uglify issue (see parallel bugs in those projects)
  * [V8 issue 1822](http://code.google.com/p/v8/issues/detail?id=1822) - No .subarray or .set or ArrayBuffer
  * [V8 Issue 1630](http://code.google.com/p/v8/issues/detail?id=1630) - Compiled raytrace benchmark is very slow. Update: Looks like this is the case with most or all Emscripten benchmarks now.
  * [Chromium Issue 64600](http://code.google.com/p/chromium/issues/detail?id=64600) - Bullet demo has many GC pauses.
  * [Chromium Issue 84521](http://code.google.com/p/chromium/issues/detail?id=84521) - Doom demo crashes.
  * [Chromium Issue 111107](http://code.google.com/p/chromium/issues/detail?id=111107) - Javascript call not made or its side effects are not preserved

## node.js

  * [Node Issue 2476](https://github.com/joyent/node/issues/2476) - UglifyJS incorrectness in newer Node (intermittent failures in test_linespecific, and constant failures in speak.js)
  * [Node Issue 2280](https://github.com/joyent/node/issues/2280) - Creating large typed arrays crashes

## Opera

  * The CPython demo and others do not run due to a bug in Opera's JS engine. Opera has been informed, but does not have a public bug tracker to link to.

## LLVM

  * [Bug 12537](http://llvm.org/bugs/show_bug.cgi?id=12537) - boost byval optimization error
  * [Bug 12351](http://llvm.org/bugs/show_bug.cgi?id=12351) - Me&My Shadow breaks with LTO
  * [Bug 10850](http://llvm.org/bugs/show_bug.cgi?id=10850) - LLVM 3.0 (svn) crashes on libc++ test.
  * [Bug 9893](http://llvm.org/bugs/show_bug.cgi?id=9893) - `pvs.cpp` from sauer fails in clang.

## Closure Compiler

  * [Closure Compiler Issue 657](http://code.google.com/p/closure-compiler/issues/detail?id=657) - g--0.0 fails to parse in ammo.js
  * [Closure Compiler Issue 540](http://code.google.com/p/closure-compiler/issues/detail?id=540) - Compiler crash
  * [Closure Compiler Issue 492](http://code.google.com/p/closure-compiler/issues/detail?id=492) - Emscriptened CPython hits a hardcoded iteration limit during Closure analysis.
  * [Closure Compiler Issue 534](http://code.google.com/p/closure-compiler/issues/detail?id=534) - OutOfMemoryError on LLVM-optimized ammo.js.

## UglifyJS

  * [UglifyJS Issue 294](https://github.com/mishoo/UglifyJS/issues/294) - Incorrectness with newer Node (see linked Node bug)