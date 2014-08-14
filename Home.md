![logo](http://dl.dropbox.com/u/80664946/emscripten_logo.jpg)

This is the wiki for the Emscripten **LLVM** to **JavaScript** compiler. This wiki is for documentation about Emscripten that is:
  * Under construction or for features that have not been fully developed
  * informal and unofficial documentation about the product
  * Time sensitive and requires update faster than can get into the main documentation set.

Official documentation can be found on the [Emscripten site](http://kripken.github.io/emscripten-site/).  


## Wiki Migration and Cleanup

The [Emscripten site](http://kripken.github.io/emscripten-site/index.html) went live on Github pages on Friday 25th July, 2014. Most of the wiki documents that were hosted here on the wiki have been [migrated to the new site](#Migrated wiki articles). 

There are instructions on building the site on the [About site](http://kripken.github.io/emscripten-site/docs/site/about.html#building-the-site) link on the bottom of every page.

The sections below provide links to the migrated articles and an outline of what has/has not been migrated. Note that these links may break as the documents are reviewed and updated in the main site. If they move and the links break, search for the title in the site. 

#### Migrated wiki articles

 * [[Home]] (here) 
   * [Get in touch](http://kripken.github.io/emscripten-site/docs/introducing_emscripten/contact.html)
   * [News](http://kripken.github.io/emscripten-site/index.html#news)
   * [Technical Documentation](http://kripken.github.io/emscripten-site/docs/index.html)
   * [Bug Reports](http://kripken.github.io/emscripten-site/docs/introducing_emscripten/bug_reports.html)
   * [Contributing](http://kripken.github.io/emscripten-site/docs/contributing/contributing.html)
     * [Code Reviews](http://kripken.github.io/emscripten-site/docs/contributing/contributing.html#code-reviews)
     * [Branches of Interest](http://kripken.github.io/emscripten-site/docs/contributing/contributing.html#branches-of-interest)
   * [[Porting Examples and Demos]] (created on wiki)

 * [Asm pointer casts](http://kripken.github.io/emscripten-site/docs/coding/Asm-pointer-casts.html)
 * [Browser limitations](http://kripken.github.io/emscripten-site/docs/coding/Browser-limitations.html) 
 * [Building Projects](http://kripken.github.io/emscripten-site/docs/compiling/Building-Projects.html) 
 * [Code Generation Modes](http://kripken.github.io/emscripten-site/docs/compiling/Code-Generation-Modes.html) 
 * [CodeGuidelinesAndLimitations](http://kripken.github.io/emscripten-site/docs/coding/CodeGuidelinesAndLimitations.html)
 * [Debugging](http://kripken.github.io/emscripten-site/docs/coding/debugging/Debugging.html#debugging-wiki-import) 
 * [Developer's Guide](http://kripken.github.io/emscripten-site/docs/contributing/developers_guide.html) 
 * [EGL Support in Emscripten](http://kripken.github.io/emscripten-site/docs/coding/multimedia_and_graphics/EGL-Support-in-Emscripten.html) 
 * [embind](http://kripken.github.io/emscripten-site/docs/coding/connecting_cpp_and_javascript/embind.html) 
 * [Emscripten browser environment](http://kripken.github.io/emscripten-site/docs/coding/Emscripten-browser-environment.html) 
 * [Emscripten SDK](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html) 
 * [FAQ](http://kripken.github.io/emscripten-site/docs/introducing_emscripten/FAQ.html) 
 * [Filesystem API](http://kripken.github.io/emscripten-site/docs/api_reference/Filesystem-API.html)
 * [Filesystem Guide](http://kripken.github.io/emscripten-site/docs/packaging/Filesystem-Guide.html) 
 * [GC](http://kripken.github.io/emscripten-site/docs/coding/Garbage_Collection.html) 
 * [Getting started on Mac OS X](http://kripken.github.io/emscripten-site/docs/contributing/building_from_source/Getting-started-on-Mac-OS-X.html) 
 * [Interacting with code](http://kripken.github.io/emscripten-site/docs/coding/connecting_cpp_and_javascript/Interacting-with-code.html) 
 * [LLVM Backend](http://kripken.github.io/emscripten-site/docs/contributing/LLVM-Backend.html)
 * [LLVM Types in JavaScript](http://kripken.github.io/emscripten-site/docs/contributing/LLVM-Types-in-JavaScript.html) 
 * [OpenGL support](http://kripken.github.io/emscripten-site/docs/coding/multimedia_and_graphics/OpenGL-support.html) 
 * [Optimizing Code](http://kripken.github.io/emscripten-site/docs/optimizing/Optimizing-Code.html?highlight=optimizing%20code#optimizing-code-wiki-import) 
 * [Optimizing the source code](http://kripken.github.io/emscripten-site/docs/optimizing/Optimizing-the-source-code.html) 
 * [Running html files with emrun](http://kripken.github.io/emscripten-site/docs/compiling/Running-html-files-with-emrun.html)
 * [Talks and Publications](http://kripken.github.io/emscripten-site/docs/introducing_emscripten/Talks-and-Publications.html) 
 * [Tutorial](http://kripken.github.io/emscripten-site/docs/getting_started/Tutorial.html) 
 * [Using Emscripten on Windows](http://kripken.github.io/emscripten-site/docs/contributing/building_from_source/Using-Emscripten-on-Windows.html) 
 * [WebIDL Binder](http://kripken.github.io/emscripten-site/docs/coding/connecting_cpp_and_javascript/WebIDL-Binder.html) 
 * Using Web Audio API from Cpp with the Embind val class 
 * Synchronous Virtual XHR Backed File System Usage 


#### Not ported
 * [[Asyncify]] (Work in progress, not ready) 
 * [[External Issues]] - out of date, but still potentially relevant if updated
 * [[Roadmap]] - a little out of date. Should be maintained and wiki may well be good place for it.
 * [[Linking]] - out of date but a good placeholder for a needed document 
 * [[Using Web Audio API from Cpp with the Embind val class]] - not clear whether belongs in main doc source. TBD.
 *  Synchronous Virtual XHR Backed File System Usage - not clear whether needs to be ported. TBD.


#### Deleted
 * Compressing Downloads - method no longer recommended.
 * Getting started - manual redirect to the (ported) Tutorial
 * Package Management - idea never really took off (not supported)
 * Using Emscripten from Visual Studio 2010 - manual redirect to ported document

## Unit test suite

**Note, this still needs to be migrated**

Emscripten contains a built-in unit testing facility. A server farm performs continuous testing on the codebase on Windows 8, Ubuntu 12.10 and Mac OSX 10.7.4 systems. See the latest build results in real-time at 
[Emscripten buildbot](http://clb.demon.fi:8112/waterfall) page. The following targets exist:

 * incoming branch: win-emcc-incoming-tests, ubuntu-emcc-incoming-tests, osx-emcc-incoming-tests.
 * master branch: win-emcc-master-tests, ubuntu-emcc-master-tests, osx-emcc-master-tests.
 * The target win-emcc-incoming-code-test tests the compilation and deployment of a few simple WebGL applications.

The unit tests are run immediately after a commit occurs on incoming or master branches. Reports are logged live to IRC at #emscripten on the Mozilla network. 

The OSX and Ubuntu buildbots also run the Emscripten benchmarks after the unit tests (The benchmarks are not supported on Windows at the moment, [#729](https://github.com/kripken/emscripten/issues/729)). 

Not all tests necessarily pass on all platforms even if the buildbots report "green" status. Some long-standing failing tests have been disabled to be able to focus on new regressions better. To track the current state of recognized failing tests, see the Emscripten [bug tracker with label tests](https://github.com/kripken/emscripten/issues?labels=tests&state=open).