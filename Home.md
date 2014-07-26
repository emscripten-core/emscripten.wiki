**The new Emscripten site is now live on [Github pages](http://kripken.github.io/emscripten/). Most of this wiki has been ported to the site, and those topics will be deleted ASAP. Please don't update them here, as any changes will not be copied.**

**There are instructions on building the site on the [About site](http://www.google.com/url?q=http%3A%2F%2Fkripken.github.io%2Femscripten%2Fdocs%2Fsite%2Fabout.html%23building-the-site&sa=D&sntz=1&usg=AFQjCNGfTsDBBXKVKdIwoCEdqyuzuZPnqg) link on the bottom of every page.**



![logo](http://dl.dropbox.com/u/80664946/emscripten_logo.jpg)

Emscripten is an **LLVM** to **JavaScript** compiler. It takes LLVM bytecode (which can be generated from C/C++ using Clang, or any other language that can be converted into LLVM bytecode) and compiles that into JavaScript, which can be run on the web (or anywhere else JavaScript can run).

Using Emscripten, you can

 * Compile C and C++ code into JavaScript and run that on the web
 * Run code in languages like Python as well, by compiling CPython from C to JavaScript and interpreting code in that on the web
 * See the [[FAQ]] for more details

### Ready to get started? [Download the SDK (or build from source)](Emscripten SDK) and then proceed to the [[Tutorial]]!

# News

 * **[Unity](https://unity3d.com/)** blogs about WebGL support and launches [two public demos](http://blogs.unity3d.com/2014/04/29/on-the-future-of-web-publishing-in-unity/). [More background info](https://blog.mozilla.org/blog/2014/03/18/mozilla-and-unity-deliver-award-winning-game-engine-to-the-web/)
 * **[[LLVM Backend]]** - The new **fastcomp** backend has been merged to master and is present in the latest SDK release. See notes in that link.
 * **[Unreal Engine 4](https://www.unrealengine.com/blog/welcome-to-unreal-engine-4)** ported to the web using Emscripten. [More info](https://blog.mozilla.org/blog/2014/03/12/mozilla-and-epic-preview-unreal-engine-4-running-in-firefox/)

# Demos

### Games and Game Engines
| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Unity Demos | [Angry Bots](http://beta.unity3d.com/jonas/AngryBots/), [Dead Trigger 2](http://beta.unity3d.com/jonas/DT2/) ([blogpost](http://blogs.unity3d.com/2014/04/29/on-the-future-of-web-publishing-in-unity/)) **new!** |  |  |  |  | 
| [Epic Citadel](http://www.unrealengine.com/html5/) | The full [Unreal Engine 3](http://www.unrealengine.com/), which was ported in 4 days <ul><li> [Announcement](http://www.unrealengine.com/en/news/epic_games_releases_epic_citadel_on_the_web/)</li><li> [Video] (http://youtu.be/BV32Cs_CMqo) and [previous announcement](http://www.unrealengine.com/en/news/mozilla_and_unreal_engine_are_unlocking_the_power_of_the_web_as_a_platform/)</li></ul> |  |  |  |  |
| [Nebula3](http://www.flohofwoe.net/demos.html) | The [Nebula3](http://flohofwoe.blogspot.com/) engine |  |  |  |  |
| [Bullet](http://kripken.github.com/ammo.js/examples/new/ammo.html) | The Bullet physics engine compiled to JavaScript with convenient automatically-generated bindings (through [ammo.js](https://github.com/kripken/ammo.js)) **updated!** |  |  |  |   |
| [Esenthel Engine](http://www.esenthel.com) | [Live Demo](http://www.esenthel.com/?id=live_demo) |  |  |  |  | 
| [Quake 3](http://www.quakejs.com/) | QuakeJS, a port of ioquake3 |  |  |  |   |
| [Doom](http://kripken.github.io/boon/boon.html) | The open source [Freedoom](http://www.nongnu.org/freedoom/) game assets running on [PrBoom](http://prboom.sourceforge.net/), which is based on the open source Doom code |  |  |  |   |
| [UNIGINE](http://crypt-webgl.unigine.com/) | Port of the [UNIGINE](http://unigine.com/) game engine by [ACTISKU](http://www.actisku.com/) |  |  |  |   |
| [BananaBread](https://developer.mozilla.org/demos/detail/bananabread) | Port of <a href="http://sauerbraten.org/">Sauerbraten/Cube 2</a>. Project page [here](https://github.com/kripken/BananaBread/). |  |  |  |   |
| [Torque 2D Demo] (http://stuff.cuppadev.co.uk/torque2d-web/) | An experimental port of the [Torque 2D] (https://github.com/GarageGames/Torque2D/wiki) game engine. [Blogpost] (http://www.cuppadev.co.uk/2013/12/torque2d-in-a-web-browser/) |  |  |  |    |
| [Nextris] (http://cheez.lt3.us/) | [Blogpost] (http://forums.tigsource.com/index.php?PHPSESSID=ac8b82fe4fe042851a596440998648c5&topic=33268.msg885283) |  |  |  |   |
| [Voxel Invaders](http://noctua-software.com/voxel-invaders/play) | [Blogpost](http://charlie137-2.blogspot.com/2013/01/voxel-invaders-ported-to-javascript.html) |  |  |  |    |
| [Dune II](http://play-dune.com/) | Port of [OpenDune](http://www.opendune.org/), an open source implementation of the classic real-time strategy game Dune II  |  |  |  |   |
| [Me & My Shadow](http://kripken.github.com/meandmyshadow.web/mams.html) | A 2D SDL platform/puzzle game (original [here](http://meandmyshadow.sourceforge.net/)) |  |  |  |    |
| [Heriswap](http://soupeaucaillou.com/games/heriswap.html) | Port of a match-3 puzzle game |  |  |  |    |
| [Ceferino](http://marco-c.github.com/ceferinoweb/) | Port of a 2D action game (also available [here](https://marketplace.mozilla.org/app/ceferino/)) |  |  |  |   |
| [SuperTux](http://forandom.github.com/WebSupertux/) | Port of SuperTux by @forandom |  |  |  |   | 
| [Transport Tycoon Deluxe](http://play-ttd.com/) | port of <a href="http://www.openttd.org/en/">OpenTTD</a> by caiiiycuk |  |  |  |  |
| [Box2D](http://kripken.github.io/box2d.js/webgl_demo/box2d.html) |  The Box2D physics engine compiled to JavaScript with convenient automatically-generated bindings (through [box2d.js](https://github.com/kripken/box2d.js)) |  |  |  |  |
| [Online Freecell solver (Text-based)](http://fc-solve.shlomifish.org/js-fc-solve/text/) | Port of libfreecell-solver (part of [Freecell Solver](http://fc-solve.shlomifish.org/)) to JavaScript, with some jQuery glue |  |  |  |  |
| [ScummVM ported to HTML5](http://clb.demon.fi/html5scummvm/) | Demos of Monkey Island 1, Sam & Max, Day of the Tentacle, Indiana Jones and other LucasArts classics in your web browser! |  |  |  |  |
| [drahtkern tech demo](http://www.made-apps.biz/Media/Documents/html5/techdemo/drahtkern.html) | A cross-platform 3D engine techdemo developed by [MADE](http://www.made-apps.biz) |  |  |  |  |
| [Open Syobon Action](http://int3.github.io/open-syobon-action.js/) | A parody of Super Mario. [Original here.](http://sourceforge.net/projects/opensyobon/) |  |  |  |  |
| [Randomedia Game](http://hmoraldo.github.io/randomedia/randomedia.html) | An endless game with aliens and sheeps. Source code on [Github](https://github.com/hmoraldo/randomediaGameJs). |  |  |  |  |
| [Minko Engine](http://minko.io/engine) | A free and open source 3D engine for HTML5, iOS, Android, Windows, Mac and Linux. |  |  |  |  |
| [Minko - Sponza](http://minko.io/showcase/sponza/) | The famous Sponza 3D model rendered with the Minko Engine. |  |  |  |  |
| [Minko - Venus de Milo](http://minko.io/showcase/venus-de-milo/) | A 3D scan of the Venus de Milo rendered with the Minko Engine. |  |  |  |  |
| [Recast.js](https://github.com/vincent/recast.js) | - Port of [Recast](https://github.com/memononen/recastnavigation) navigation mesh library |  |  |  |  |
|  |  |  |  |  |  |

### Emulators

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [JSMESS](http://jsmess.textfiles.com/) | JavaScript port of the [MESS](http://www.mess.org/) emulator |  |  |  |  |
| [Classic Mac OS](http://jamesfriend.com.au/pce-js/) | Mac Plus emulator using [PCE](http://www.hampa.ch/pce/) |  |  |  |  |
| [Moonjs] (http://svtsim.com/moonjs/agc.html) | Simulator for the [Apollo Guidance Computer] (http://www.ibiblio.org/apollo/) (AGC) used in the Apollo Program's lunar missions |  |  |  |  |
| [JS-VBA-M](http://dl.dropbox.com/u/20328726/vbamjs/index.html) | Port of VBA-M by ILOVEPIE |  |  |  |  |
| [VICE.js](https://github.com/rjanicek/vice.js) | Versatile Commodore Emulator for JavaScript |  |  |  |  |

### Application Frameworks

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [pepper.js](http://trypepperjs.appspot.com/examples.html) | Ports of miscellaneous PNaCl apps (earth, voronoi, bullet, etc.) |  |  |  |  |
| [Qt](http://vps2.etotheipiplusone.com:30176/redmine/projects/emscripten-qt/wiki/Demos) | Ports of various Qt demos |  |  |  |  |

### Programming Languages

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [C/C++](http://kripken.github.io/clangor/demo.html) | Clang and LLVM |  |  |  |  |
| [Lua](http://kripken.github.io/lua.vm.js/repl.html) | The Lua VM, ported in [lua.vm.js](https://github.com/kripken/lua.vm.js) **updated!** |  |  |  |  |
| [Dao](http://daovm.net/demo.html) | Port of the [Dao](http://daovm.net/) language |  |  |  |  |
| [mruby](http://joshnuss.github.io/mruby-web-irb/) | Port of [mruby](https://github.com/mruby/mruby), a lightweight implementation of the Ruby language |  |  |  |  |
|[Python, Ruby, Lua](http://repl.it)|The popular dynamic languages Python, Ruby and Lua, compiled to JavaScript ([Older Python demo](http://syntensity.com/static/python.html) ) |  |  |  |  |
| [Perl](http://themucker.github.io/plu/) | Port of (micro)perl-5.16.3 |  |  |  |  |

### Tutorials

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [Developing a Simple Game of Air Hockey Using C and OpenGL ES 2 for Android, iOS, and the Web](http://www.learnopengles.com/developing-a-simple-game-of-air-hockey-using-c-and-opengl-es-2-for-android-ios-and-the-web/) | This is a set of tutorials that takes a look at a very simple game developed for Android and ports it to the web by using emscripten. |  |  |  |  |
|  |  |  |  |  |  |


#### WIP

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [Cocos2D-X](http://www.cocos2d-x.org/projects/cocos2d-x/wiki/Emscripten_usage) |  |  |  |  |  |
|  |  |  |  |  |  |

### Utilities

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [openFrameworks](https://googledrive.com/host/0B1umgNr4X9vMb2V3UUJXSEZFc28/example_custom_egl.html) | openFrameworks ported via Emscripten **new!** |  |  |  |  |
| [Vim.js](http://coolwanglu.github.io/vim.js/web/vim.html) | Vi IMproved |  |  |  |  |
| [GnuPG](http://manuels.github.io/unix-toolbox.js-gnupg/) | The GNU Privacy Guard suite |  |  |  |  |
| [OpenSCAD](http://www.fabfabbers.com/openscad) | Solid 3D CAD Modeller |  |  |  |  |
| [bardecode](http://manuels.github.com/unix-toolbox.js-exact-image/demo/) | ExactImage's barcode scanner |  |  |  |  |
| [LaTeX](http://manuels.github.com/texlive.js/website/) and [BibTeX](http://brianmingus.github.com/bibtex.js/website/) | Ports of TeX Live's pdflatex and bibtex tools (using [texlive.js] (https://github.com/manuels/texlive.js/)) |  |  |  |  |
| [ctags](http://larsxschneider.github.com/ctags.js/Example/ctags.html) | [Port](https://github.com/larsxschneider/ctags.js) of [ctags](http://ctags.sourceforge.net/) |  |  |  |  |
| [gnuplot](http://gnuplot.respawned.com/) | Port of [gnuplot](http://www.gnuplot.info/) |  |  |  |  |
| [LLVM IR](http://kripken.github.com/llvm.js/demo.html) | Compile and run LLVM IR in JS, using compiled parts of LLVM + emscripten |  |  |  |  |
| [Graphviz](http://mdaines.github.com/viz.js/example.html) | Graph visualization software (port is [here](https://github.com/mdaines/viz.js)) |  |  |  |  |
| [PNG Crush](http://richardassar.github.com/pngcrush.js/) | PNG optimizer in a web page |  |  |  |  |
| [XML schema validation](http://syssgx.github.com/xml.js/) | XML validation in pure JS using compiled libxml  |  |  |  |  |
| [hpdf.js](http://manuels.github.com/hpdf.js/) | Create PDF files in pure JS using compiled libharu |  |  |  |  |
| [SQLite](http://kripken.github.io/sql.js/test/demo.html) | SQLite compiled to JavaScript with an easy-to-use API (through <a href="https://github.com/kripken/sql.js">sql.js</a>) |  |  |  |  |
| [Text-to-Speech](http://espeak.sourceforge.net/) | eSpeak, a speech synthesizer, compiled to JavaScript.
 * [Poppler](http://syntensity.com/static/poppler.html) - PDF rendering in JavaScript, using Poppler and FreeType. Warning: Very large (>12MB) download. |  |  |  |  |
| [FreeType](http://www.syntensity.com/static/freetype.html) | TrueType font rendering in JavaScript, using FreeType |  |  |  |  |
| [Pocketsphinx.js](https://github.com/syl22-00/pocketsphinx.js) | Speech recognition in JavaScript, using [PocketSphinx](http://cmusphinx.sourceforge.net/) and the Web Audio API |  |  |  |  |
| [ogg.js](https://github.com/devongovett/ogg.js) | libogg, libvorbis, and libopus compiled to JavaScript for [Aurora.js](https://github.com/audiocogs/aurora.js) |  |  |  |  |
| [MiniSat](https://github.com/jgalenson/research.js/tree/master/minisat) | Port of the [MiniSat](http://minisat.se/) SAT solver |  |  |  |  |
| [Boolector](https://github.com/jgalenson/research.js/tree/master/boolector)  | Port of the [Boolector](http://fmv.jku.at/boolector/) SMT solver |  |  |  |  |
| [videoconverter.js](https://github.com/bgrins/videoconverter.js) | A port of the [FFmpeg](http://ffmpeg.org/) video utilities |  |  |  |  |
| [audioconverter.js](https://github.com/sopel39/audioconverter.js) | The [FFmpeg](http://ffmpeg.org/) port with lame, vorbis and fdk-aac libraries for audio transcoding |  |  |  |  |
| [PDCurses](https://github.com/coolwanglu/PDCurses-emscripten) | Port of [PDCurses](http://pdcurses.sourceforge.net/) |  |  |  |  |
| [astyle.js](https://github.com/tzikis/astyle.js) | Port of [Artistic Style](http://astyle.sourceforge.net/) | [sass.js](https://github.com/medialize/sass.js) | Port of [libsass](https://github.com/hcatlin/libsass) |  |  |
| [epanet.js](http://epanet.de/js/) | Hydraulic analysis of water supply networks |  |  |  |  |
| [TinyGL.js](https://github.com/humu2009/tinygl.js) | Implementation of a subset of OpenGL 1.1 compatible API in JavaScript |  |  |  |  |
|  |  |  |  |  |  |

### Graphics

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [OpenGL ES 2.0 Gears](http://people.mozilla.org/~eakhgari/es2gears.html)  | OpenGL ES 2.0 rendering compiled to WebGL |  |  |  |  |
| [Rawson.js](http://dev.tag.is/rawson.js/) | An experimental [Camera RAW](http://en.wikipedia.org/wiki/Raw_image_format) viewer in Javascript, based on an emscripten port of [dcraw.c](http://www.cybercom.net/~dcoffin/dcraw/) |  |  |  |  |
| [Crunch DXT1 Texture Compression] (http://www-cs-students.stanford.edu/~eparker/files/crunch/more_info.html)  | Using [Crunch] (https://code.google.com/p/crunch/) to compress DXT1 textures for use in browsers supporting [compressed textures] (http://www.khronos.org/registry/webgl/extensions/WEBGL_compressed_texture_s3tc/). Online [demo page] (http://www-cs-students.stanford.edu/~eparker/files/crunch/decode_test.html) using library. |  |  |  |  |
| [Topologic](http://ef.gy/webgl/topologic.html) | Simple viewer for higher-dimensional geometric primitives and fractals. |  |  |  |  |
| [Verovio](http://www.verovio.org) | A library for engraving MEI music notation into SVG |  |  |  |  |

### Other Examples

| Name | Description | Author | Submitted | Link | Source |
| ---- | ---- | ---- | ---- | ---- | ---- |
| [zopfli.js](http://imaya.github.io/zopfli.js/)  | [Zopfli](https://code.google.com/p/zopfli/), slow but smaller zlib/gzip compression |  |  |  |  |
| [zpipe](https://github.com/richardassar/zpipe) | zlib compiled to JS |  |  |  |  |
| [zee.js](https://github.com/kripken/zee.js) | Another port of zlib to JS (focused on compressing/decompressing of gzip files) |  |  |  |  |
| [lzma.js](https://github.com/kripken/lzma.js) | LZMA ported to JS |  |  |  |  |
| [sql.js](https://github.com/kripken/sql.js) | SQLite ported to JS |  |  |  |  |
| [libtess2.js](https://github.com/claus/libtess2.js) | libtess2 compiled to JavaScript |  |  |  |  |
| [Projects using asm.js](https://github.com/dherman/asm.js/wiki/Projects-using-asm.js) |  |  |  |  |  |


# Technical Documentation

 * [[FAQ]] - Goals of this project, what it can be used for, architecture overview, etc.
 * Developer tweets: [@kripken](http://twitter.com/#!/kripken)
 * Developer blog: [kripken/azakai](http://mozakai.blogspot.com/) (also [this](http://syntensity.blogspot.com/))
  * [Blogpost on compiling libraries from C/C++ to JavaScript](http://mozakai.blogspot.com/2012/03/howto-port-cc-library-to-javascript.html), specifically how [xml.js](https://github.com/kripken/xml.js) was ported
  * [Blogpost on asynchronous startup in compiled code](http://mozakai.blogspot.com/2012/07/bananabread-or-any-compiled-codebase.html)
 * Blogs around the web:
  * [Blogpost on compiling a platform game, Nook, using Emscripten](http://www.toonormal.com/2012/04/27/nook-and-emscripten-a-technical-look-at-c-gamedev-in-the-browser/)
 * [[Roadmap]]
 * [[Talks-and-Publications]] - Talks and publications about Emscripten
 * [[Interacting with Code]]: How to communicate with the compiled code from normal handwritten JavaScript
 * [[Building Projects]]: How to use Emscripten to build projects using their existing makefiles, etc.
 * [[Filesystem Guide]]: How to preload and embed resources with Emscripten
 * [[Filesystem API]]: Overview of the Filesystem API methods
 * [[embind]]: Docs for embind, a convenient way to use compiled C++ code from normal JavaScript
 * [[Debugging]]: Check here if things go wrong
 * [[EGL support in Emscripten]]
 * [[Browser limitations]]: Describes hard limits and unsupported features on different browsers that Emscripten cannot workaround
 * [[Running html files with emrun]]: How to use the `emrun` command line tool
 * DRAFT: [[Library Support]] - A discussion about how to provide common prebuilt libraries

# Get in Touch

 * IRC: **#emscripten** on *irc.mozilla.org*
 * Mailing list: [emscripten-discuss](http://groups.google.com/group/emscripten-discuss)
 * [Unofficial Google+ page](https://plus.google.com/100622854474489221138)

## Bug Reports

You can file issues here on GitHub. If relevant, please supply the original source, the generated .ll, and the generated .js files (in a gist, pastebin, or any other method). It's very helpful to compile with `EMCC_DEBUG=1` in the environment, and grab the `/tmp/emscripten_temp/emcc-*` files (note - you should empty that directory manually before, so it only contains new content), that will include the bytecode, ll, and JS in several stages.

With the new fastcomp [[LLVM-Backend]], emscripten now has three repos: this one for emscripten, one for emscripten's LLVM fork and one for emscripten's clang fork. In general, please file bugs **here** unless you are sure the bug is specific to one of those. Pull requests of course go to the proper repo.

# Contributing

Anyone is welcome to help with Emscripten development. Feel free to get in touch with other community members on IRC or on the mailing list (links above), or through issues here on GitHub.

If you find Emscripten useful and want to help out, a good starting point is to look through the issue tracker here: many issues can be resolved without an in-depth knowledge of compiler internals. And when you help out with those, it leaves more time for the developers that do work on compiler internals to do compiler internal-ey stuff :) so everyone benefits. Also, helping out with issues is a good way to learn more about the project.

If you work on Emscripten itself, check out the [[Developer's Guide]].

Patches should be submitted as pull requests. When submitting patches, please:

 * Add yourself to the AUTHORS file (if you aren't already there). By adding yourself, you agree to license your code under the project's open source licenses (MIT/LLVM).
 * You should run all the automatic tests and make sure they pass (python tests/runner.py). Patches that are simple enough (for example, just add library functions that were not used before) might not need this, but most will. Please mention in the pull request or issue which tests you ran.
 * Please make your pull request to **incoming**, not master. Code in incoming will have tests run on it, and will later merge to master when they all pass.
 * If you add any new functionality or fix an existing bug, add an automatic test to tests/runner.py.
 * Please do not include merge commits in pull requests; include only commits with the new relevant code.

### Code Reviews

Current status: In general, kripken should review pull requests before merging. Exceptions are subprojects that are 'owned' by other people (so they should just push to incoming directly):

 * OpenAL and audio in general: @ehsan
 * embind: @imvu
 * Windows stuff: @juj

## Branches of interest

 * **master** - Always safe to pull from, the test suite always passes on it
 * **incoming** - Where new code lands before tests have been done
 * **llvmsvn** - Where work to support a new version of LLVM lands. Activity typically begins near the end of an LLVM 6-month dev cycle. When LLVM launches the new version, we merge this branch to master and incoming, at which point our support officially moves to that new LLVM version (we only support one at a time)

## Unit test suite

Emscripten contains a built-in unit testing facility. A server farm performs continuous testing on the codebase on Windows 8, Ubuntu 12.10 and Mac OSX 10.7.4 systems. See the latest build results in real-time at 
[Emscripten buildbot](http://clb.demon.fi:8112/waterfall) page. The following targets exist:

 * incoming branch: win-emcc-incoming-tests, ubuntu-emcc-incoming-tests, osx-emcc-incoming-tests.
 * master branch: win-emcc-master-tests, ubuntu-emcc-master-tests, osx-emcc-master-tests.
 * The target win-emcc-incoming-code-test tests the compilation and deployment of a few simple WebGL applications.

The unit tests are run immediately after a commit occurs on incoming or master branches. Reports are logged live to IRC at #emscripten on the Mozilla network. 

The OSX and Ubuntu buildbots also run the Emscripten benchmarks after the unit tests (The benchmarks are not supported on Windows at the moment, [#729](https://github.com/kripken/emscripten/issues/729)). 

Not all tests necessarily pass on all platforms even if the buildbots report "green" status. Some long-standing failing tests have been disabled to be able to focus on new regressions better. To track the current state of recognized failing tests, see the Emscripten [bug tracker with label tests](https://github.com/kripken/emscripten/issues?labels=tests&state=open).