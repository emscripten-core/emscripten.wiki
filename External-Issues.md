# Emscripten issues in browser bug trackers

Emscripten is on the edge of what JavaScript engines are meant to do, so we often bump into JS engine bugs. This page links to issues in browser bug trackers that are related to Emscripten.

## Firefox/SpiderMonkey

  * [Mozilla Bug 653967](https://bugzilla.mozilla.org/show_bug.cgi?id=653967) - Bullet is slow in worker.
  * [Mozilla Bug 644004](https://bugzilla.mozilla.org/show_bug.cgi?id=644004) - Compiling Poppler test fails due to out of memory.
  * [Mozilla Bug 593659](https://bugzilla.mozilla.org/show_bug.cgi?id=593659) - Emscripten uses lots of memory.
  * [Mozilla Bug 610296](https://bugzilla.mozilla.org/show_bug.cgi?id=610296) - Code in a closure is slower.
  * [Mozilla Bug 610438](https://bugzilla.mozilla.org/show_bug.cgi?id=610438) - Tracing does poorly on compiled Bullet.
  * [Mozilla Bug 610440](https://bugzilla.mozilla.org/show_bug.cgi?id=610440) - Tracing heuristics do poorly on compiled Bullet.
  * [Mozilla Bug 612019](https://bugzilla.mozilla.org/show_bug.cgi?id=612019) - Tracing typed arrays is fast, but combined with method JIT loses most of that.

## Chrome/V8

  * [Chromium Issue 64600](http://code.google.com/p/chromium/issues/detail?id=64600) - Bullet demo has many GC pauses.
  * [Chromium Issue 84521](http://code.google.com/p/chromium/issues/detail?id=84521) - Doom demo crashes.

## Opera

  * The CPython demo and others do not run due to a bug in Opera's JS engine. Opera has been informed, but does not have a public bug tracker to link to.

## LLVM

  * [Bug 9893](http://llvm.org/bugs/show_bug.cgi?id=9893) - `pvs.cpp` from sauer fails in clang.
  * [Bug 9894](http://llvm.org/bugs/show_bug.cgi?id=9894) - `rendermodel.cpp` from sauer fails in clang.

## Closure Compiler

  * [Closure Compiler Issue 492](http://code.google.com/p/closure-compiler/issues/detail?id=492) - Emscriptened CPython hits a hardcoded iteration limit during Closure analysis.
