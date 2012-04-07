Emscripten supports most of the subset of OpenGL that maps directly to WebGL. That is basically equivalent to OpenGL ES 2.0 minus clientside arrays. Run `python tests/runner.py browser.test_glgears` for an example.

See `src/library_gl.js` for details.
