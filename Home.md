![logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/47/Emscripten_logo.svg/2000px-Emscripten_logo.svg.png)

This is the wiki for the Emscripten **LLVM** to **JavaScript** compiler. This wiki is for documentation about Emscripten that is:
  * Under construction or for features that have not been fully developed
  * informal and unofficial documentation about the product
  * Time sensitive and requires update faster than can get into the main documentation set.


**You probably want to visit [the main Emscripten website](http://kripken.github.io/emscripten-site/)**.
===========

## Wiki Migration and Cleanup

The [Emscripten site](http://kripken.github.io/emscripten-site/index.html) went live on Github pages on Friday 25th July, 2014. Most of the wiki documents that were hosted here on the wiki have been migrated. 

There are instructions on building the site on the [About site](http://kripken.github.io/emscripten-site/docs/site/about.html#building-the-site) link on the bottom of every page.

## Demos and Examples

Here is the [list of demos and examples](Porting-Examples-and-Demos)

## Unit test suite

**Note, this still needs to be migrated**

Emscripten contains a built-in unit testing facility. A server farm performs continuous testing on the codebase on Windows 8, Ubuntu 12.10 and Mac OSX 10.7.4 systems. See the latest build results in real-time at 
[Emscripten buildbot](http://ec2-54-213-252-128.us-west-2.compute.amazonaws.com:8112/#/) page. The following targets exist:

 * incoming branch: win-emcc-incoming-tests, ubuntu-emcc-incoming-tests, osx-emcc-incoming-tests.
 * master branch: win-emcc-master-tests, ubuntu-emcc-master-tests, osx-emcc-master-tests.
 * The target win-emcc-incoming-code-test tests the compilation and deployment of a few simple WebGL applications.

The unit tests are run immediately after a commit occurs on incoming or master branches. Reports are logged live to IRC at #emscripten on the Mozilla network. 

The OSX and Ubuntu buildbots also run the Emscripten benchmarks after the unit tests (The benchmarks are not supported on Windows at the moment, [#729](https://github.com/kripken/emscripten/issues/729)). 

Not all tests necessarily pass on all platforms even if the buildbots report "green" status. Some long-standing failing tests have been disabled to be able to focus on new regressions better. To track the current state of recognized failing tests, see the Emscripten [bug tracker with label tests](https://github.com/kripken/emscripten/issues?labels=tests&state=open).