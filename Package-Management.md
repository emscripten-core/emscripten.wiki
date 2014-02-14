This page outlines the idea of making (common) libraries available to _Emscripten_ users.

# Idea
Provide commonly used libraries at a centralized location, so additional external libraries might be build without having to patch their build system for _Emscripten_.

# Implementation
Since _Emscripten_ has not support for dynamic libraries and/or their file format a solution should not rely on the dynamic library infrastructure.
On Debian systems installing a library usually is done via `dpkg` or `apt` tools. Arguments necessary for linking with a library are commonly provided by invoking `pkg-config`.

These mechanism could be adopted for _Emscripten_ in a simplified manner.
In contrast to common *nix systems, _empkg-tools_ can work with multiple versions of a package in parallel.

## empkg - Emscripten package management tool
empkg has a strict separation of package versions. This enables the coexistence of multiple versions of a package. It also constraints the installation of such packages. For this coexistence to work they have to be installed separately and thus are not available via a global path.
In general, if no explicit package version is stated, empkg uses the latest found.

### Downloading package sources
    empkg get <package_name>[=version] <package_name>[=version] ...

### Building package sources
    empkg build <package_name>[=version] <package_name>[=version] ...

### Installing package
    empkg install <package_name>[=version] <package_name>[=version] ...  

## Internas
### Package repository
All package metadata currently exists in https://github.com/abergmeier/emscripten-libs. New packages or changes to already existing ones should be applied via Pull-Requests on that repository.

### Package metadata
The Package metadata is stored in `package.json` files and as a format very similar to [NPM](http://package.json.nodejitsu.com/). The main difference is that empkg introduces inheritance within the JSON configurations. As such, there are 2 files processed:

1. A `<package_name>/package.json` file, which defines common properties for the package
2. A `<package_name>/<version>/package.json` file, which overrides properties from the former file. This leads to much smaller version specific files.

Also to enable a package version in `<package_name>/<version>/package.json`, the `version` has to be added to a `<package_name>/versions` file.


3. Checks whether the directory `EM_LIBS/sources/<package name>/<version>` is available and warns for overwrite if it is.
4. On success downloads (and overwrites) the version to `EM_LIBS/sources/<package name>/<version>`.

#### `empkg-build` - a tool to build downloaded library sources
    empkg-build [--download] <package name> <package name>

1. If `--download` argument is present, tries to invoke `empkg-get` first and fail if it fails.
2. If a valid build timestamp is found return successfully.
3. Invoke build commands in `build` attribute of `versions` file. A full build cycle has to take place (consisting e.g. of `configure`, `make`, `make install`).
The installation directory to use is set as the environment variable `EMSCRIPTEN_SYSTEM_ROOT`.
5. If building succeeds, create new build timestamp file.

#### `empkg-config` - a tool for getting building/linking configuration of library
    empkg-config [--cflags] [--libs] <package name> <package name>

1. Limits `pkg-config` to searching in `EM_LIBS/system` directory.
2. Passes all arguments to `pkg-config` and returns its output.

##### Format of `versions`
The `versions` file is a _JSON_ version of the data needed to download and build the sources.
Entries in the upper section are derived by the version sections.

`ignore_archive_root` may be set when an archive does not contain the source directly (but contains an intermediate root folder).

    { "maintainers"        : [ { "name" : "Alon Zakai",
                                 "email": "azakai@mozilla.org"
                               }
      ],
      "build"              : [ "emconfigure ./configure",
                               "emmake make",
                               "emmake make install" ],
      "ignore_archive_root": true,
      "versions"           : [ { "version": "1.2.7",
                                 "src"    : "https://github.com/madler/zlib/archive/v1.2.7.zip"
                               }
      ]
    }

##### Build environment
The build environment emulates a default *nix environment. Notable differences:
- Current _Emscripten_ path is added to `PATH` environment variable. Thus all `em*`-commands can be called unprefixed.
- All libraries have an isolated build and installation directory. This way multiple versions of libraries can coexist. The installation path (AKA `prefix`) can be found in `EMSCRIPTEN_SYSTEM_ROOT` environment variable.
- Search path for `pkg-config` is limited to paths of _Emscripten_ libraries only (via setting `PKG_CONFIG_LIBDIR`). This way it should be save to use `pkg-config`, as long as the environment is not disregarded or `PKG_CONFIG_LIBDIR` overwritten.

### Pro
* Less to no work for users
* Higher chances for pushing patches upstream
* Handles multiple versions of same library

### Contra
* Might not fit every usage scenario
* Library has to be available via sourcecode
* Maintainance necessary

# Builders
## Shell
Executes a command in shell

## Pkgconfig
Builds a valid pkg-config file