This page outlines the package management used for Emscripten.
The idea was to provide commonly used libraries at a centralized location, so these libraries need to be ported only once and to ease the hurdle to Emscripten. The usage should hereby be familiar to already present package management systems like _apt_ and _npm_. Arguments necessary for linking with a library are commonly provided by invoking `pkg-config`.

# empkg - Emscripten package management tool
For the front end handling with packages, there is a new commandline tool called `empkg`.
empkg has a strict separation of package versions. This enables the coexistence of multiple versions of a package. It also constraints the installation of such packages. For this coexistence to work, packages have to be installed separately and thus are not available via a global path. For empkg this means the libraries need to have a valid PkgConfig configuration, in order to query the necessary package parameters.
In general, if no explicit package version is stated, empkg uses the highest found.

Similar to tools like `git` and `apt-get`, `empkg` has several commands:

    empkg <command> [pkg]

## Available commands

* `get`**|** Downloading package sources

        empkg get <package_name>[=version] <package_name>[=version] ...

* `build`**|** Building package sources and installing content

        empkg build <package_name>[=version] <package_name>[=version] ...

 This command does not guarantee a clean build with previous build state present! To build packages cleanly a second or third time, use `rebuild` instead. 

* `remove`**|** Removing an installation

        empkg remove <package_name>[=version] <package_name>[=version] ...

* `purge`**|** Remove the package installation and sources

        empkg purge <package_name>[=version] <package_name>[=version] ...

* `rebuild`**|** Rebuilds and installs all local installed packages

        empkg rebuild

* `list`**|** Lists all installed packages

        empkg list

### Remarks
The `empkg` tool currently does not handle dependencies. This means the user has to compile in dependency order manually.

# `empkg-config`
A tool for getting building/linking configuration of library

    empkg-config [--cflags] [--libs] <package name> <package name>

1. Limits `pkg-config` to searching in `EM_LIBS/system` directory.
2. Passes all arguments to `pkg-config` and returns its output.

# Examples
## Build Emscripten project with FreeImage
_FreeImage_ is an image library, which depends on _zlib_. Thus it is necessary to get both source packages.

 1. Get the source packages:

        empkg get freeimage zlib

    This downloads the latest version of the source packages of _freeimage_ and _zlib_ available for Emscripten.
 2. Then it is necessary to build and install the package. Note that the dependant can only be compiled once the dependency was compiled:
    
        empkg build zlib freeimage

    No further actions are necessary, because `empkg` knows the commands necessary to build and install the packages.
 3. Now you need to add the compile and link flags of these 2 libraries to your build. You can retrieve these with:
    
        empkg-config --cflags zlib freeimage
        empkg-config --libs zlib freeimage

# Internas
## Package repository
All package metadata currently exists in https://github.com/abergmeier/emscripten-libs. New packages or changes to already existing ones should be applied via Pull-Requests on that repository.

## Package metadata
The package metadata is stored in `package.json` files and as a format very similar to [NPM](http://package.json.nodejitsu.com/). The main difference is that empkg introduces inheritance within the JSON configurations. As such, there are 2 files processed:

1. A `<package_name>/package.json` file, which defines common properties for the package
2. A `<package_name>/<version>/package.json` file, which overrides properties from the former file. This leads to much smaller version specific files.

Also to enable a package version file `<package_name>/<version>/package.json`, the `version` has to be added to a `<package_name>/versions` file.

## Extensions to `package.json`
While the metadata is very similar to NPM, there are some extensions.

* `ignore_archive_root`

  With this _boolean_ property, the root directory of archives may be ignored.
* `engines`

  The `engines` property works similar to NPM, with the exception, that as an engine for now only `emscripten` is set to the current emscripten version.

* `scripts/build`

  The additional list property is added to the scripts, so that _builders_ can be added for executing. The commands get executed when building the package from source.

* `src`

  The property describes the location of the source archive available for download

## Build environment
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

# Limitations
Currently empkg only works with remote data. It does not cache any data locally.

# Future
## Local data
For saving data locally `libgit2` could be used. Next the changes to the different commands are illustrated.

### `empkg get`

1. Download package metadata for `mylib` in version `1.0`.
2. Check whether a branch `meta_mylib` is present.
   
   *Yes*: Switch to branch `meta_mylib` and delete all files.

   *No*: Create branch `meta_mylib`
3. Convert json to files.
4. Download source package (out of metadata) of `mylib` in version `1.0`.
5. Extract content of downloaded source package to temporary directory.
6. Check whether a branch `src_mylib` is present.

   *Yes*: Switch to branch `src_mylib` and delete all files. Optionally, we could make empkg guess, which was the previous version and check out this one.

   *No*: Create branch `src_mylib` and add extracted files

7. Commit changes
8. Tag commit as `src_mylib_1.0`

### `empkg build`

1. Remove the path `sources/mylib/1.0`
2. Export the tag `1.0` to `sources/mylib/1.0`
3. Access the build scripts from tag `meta_mylib_1.0`
4. Invoke build

### `empkg cache`
Since we cache source (and possibly prebuilt archives), we need a way of handling the cache.

## Package dependencies
Before adding automated handling for package dependencies, the mechanisms used in `aptitude` and `npm` should be analyzed first.

## Prebuilt libraries
To prevent users from having to compile the source packages, it would be more beneficial to have a server build the packages automatically.
