Emscripten supports the WebGL-friendly subset of OpenGL, basically what maps directly to WebGL.

* Online demo [here](http://people.mozilla.org/~eakhgari/es2gears.html).
* Run `python tests/runner.py browser.test_glgears` for an example. For other examples, run just `python tests/runner.py browser`.
* Code is in `src/library_gl.js`.

## What is the "WebGL-friendly subset of OpenGL"?

The WebGL-friendly subset of OpenGL is basically what maps directly to WebGL, call to call. That includes almost all of OpenGL ES 2.0, except for client-side arrays. The reason they are missing from WebGL is because they are less efficient than properly using GPU-side data. Similarly, if we emulated client-side arrays here, we would end up with very bad performance, since we would need to upload the data on each call to glDrawArrays etc. (Even if there are two calls one after the other, we can't know the data did not change!) So in practical terms full OpenGL ES 2.0 emulation would be convenient, but lead to bad performance so in practice you would need to properly rewrite your code to a WebGL-friendly subset anyhow.

## Writing for the WebGL-friendly subset of OpenGL

See the files in tests/glbook and their git history for some simple examples ported to that subset.

A very useful tool is the `webgl.verbose` option in Firefox. If you compile code that uses clientside arrays, that option will give you a warning when there isn't a bound buffer and so forth. It will also warn you of other differences between OpenGL and WebGL.

## What about glBegin/gEnd etc.?

We do not currently support OpenGL aspects present on desktop GL or on OpenGL ES prior to 2.0, like immediate model, GL_QUADS, etc. However we are investigating emulating some of them.
