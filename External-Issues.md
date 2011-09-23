# Emscripten issues in browser bug trackers

Emscripten is on the edge of what JavaScript engines are meant to do, so we often bump into JS engine bugs. This page links to issues in browser bug trackers that are related to Emscripten.

## Firefox/SpiderMonkey

  * [Mozilla Bug 687951](https://bugzilla.mozilla.org/show_bug.cgi?id=687951) - "too much recursion"
  * [Mozilla Bug 687127](https://bugzilla.mozilla.org/show_bug.cgi?id=687127) - sqlite is slow on TI
  * [Mozilla Bug 686919](https://bugzilla.mozilla.org/show_bug.cgi?id=686919) - sqlite is wrong on TI
  * [Mozilla Bug 681062](https://bugzilla.mozilla.org/show_bug.cgi?id=681062) - dlmalloc is slow on SpiderMonkey
  * [Mozilla Bug 681004](https://bugzilla.mozilla.org/show_bug.cgi?id=681004) - fasta is slow on TI+closure
  * [Mozilla Bug 680951](https://bugzilla.mozilla.org/show_bug.cgi?id=680951) - primes benchmark has regressed in speed.
  * [Mozilla Bug 678687](https://bugzilla.mozilla.org/show_bug.cgi?id=678687) - ammo.js is slower with TI.
  * [Mozilla Bug 610296](https://bugzilla.mozilla.org/show_bug.cgi?id=610296) - Code in a closure is slower.
  * [Mozilla Bug 610438](https://bugzilla.mozilla.org/show_bug.cgi?id=610438) - Tracing does poorly on compiled Bullet.
  * [Mozilla Bug 610440](https://bugzilla.mozilla.org/show_bug.cgi?id=610440) - Tracing heuristics do poorly on compiled Bullet.
  * [Mozilla Bug 612019](https://bugzilla.mozilla.org/show_bug.cgi?id=612019) - Tracing typed arrays is fast, but combined with method JIT loses most of that.

## Chrome/V8

  * [V8 Issue 1630](http://code.google.com/p/v8/issues/detail?id=1630) - Compiled raytrace benchmark is very slow. Update: Looks like this is the case with most or all Emscripten benchmarks now.
  * [Chromium Issue 64600](http://code.google.com/p/chromium/issues/detail?id=64600) - Bullet demo has many GC pauses.
  * [Chromium Issue 84521](http://code.google.com/p/chromium/issues/detail?id=84521) - Doom demo crashes.

## Opera

  * The CPython demo and others do not run due to a bug in Opera's JS engine. Opera has been informed, but does not have a public bug tracker to link to.

## LLVM

  * [Bug 10850](http://llvm.org/bugs/show_bug.cgi?id=10850) - LLVM 3.0 (svn) crashes on libc++ test.
  * [Bug 9893](http://llvm.org/bugs/show_bug.cgi?id=9893) - `pvs.cpp` from sauer fails in clang.

## Closure Compiler

  * [Closure Compiler Issue 540](http://code.google.com/p/closure-compiler/issues/detail?id=540) - Compiler crash
  * [Closure Compiler Issue 492](http://code.google.com/p/closure-compiler/issues/detail?id=492) - Emscriptened CPython hits a hardcoded iteration limit during Closure analysis.
  * [Closure Compiler Issue 534](http://code.google.com/p/closure-compiler/issues/detail?id=534) - OutOfMemoryError on LLVM-optimized ammo.js.
