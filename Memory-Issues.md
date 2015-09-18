Games not running due to memory issues appears to be mostly an issue in Chrome, e.g.

 * https://code.google.com/p/chromium/issues/detail?id=533580
 * https://code.google.com/p/chromium/issues/detail?id=533648
 * https://code.google.com/p/chromium/issues/detail?id=417697

Possible mitigations:

 * Make sure to fully optimize the build (`-Oz`, `-O3` or `-Os`, for example); unoptimized or less-optimized builds take a lot more effort to run.
 * Use the lowest possible `TOTAL_MEMORY`.
 * Use `--separate-asm`, to split out compilation from starting to run the code, maximizing the chance that the browser can reclaim memory in between.
 * Reduce compilation memory by running some code in the Emterpreter (make sure to sure to use `EMTERPRETIFY_FILE` as well). But, this makes the interpreted code much slower.
 * Use `SPLIT_MEMORY`, to not require a single big typed array, and not require it all up front. But, this makes code run much slower.

Some of the possible mitigations decrease speed. You might want to make two builds, a normal one, and a slower-but-more-likely-to-work one, and if the first fails, you can detect that using a cookie and then suggest the user try the alternate build.