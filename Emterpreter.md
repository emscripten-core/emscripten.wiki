The Emterpreter is an experiment that compiles asm.js output from Emscripten into a binary bytecode. It also generates and interpreter capable of executing that bytecode.

For more background, see <blogpost link>

To test the Emterpreter, build with `-s EMTERPRETIFY=1`. You can also use the `EMTERPRETIFY_BLACKLIST` option to specify methods not to be emterpreted.

Current limitations:
* 255 local variables. Compile with `-O3` to reduce their number as much as possible.