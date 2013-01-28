This page should outline the idea of making prebuilt (common) libraries available to _Emscripten_ users.

### Rough idea
Provide commonly used libraries at a centralized location.

### Pro
* Less work for users
* Less compile time for users
* Libraries patched to compile for Emscripten
 * Higher chances for pushing patches upstream

### Contra
* Might not fit every usage scenario
* Library has to be available via sourcecode

### Challenges
* Create a solution, which matches most use cases
* Handle library license
* Which version of LLVM to use?
* How to handle multiple compiler flags?
* How to handle dependencies?
* Can hardly use build systems making use of ld

# Proposal 1
Format inspired by [deb package format](http://en.wikipedia.org/wiki/Deb_(file_format))

## Configuration files

#### package.json
Server file for which libraries are available and where from. Includes various versions.

	[ {
		package_version: '0.1',
		name: 'libarchive',
		license: 'http://opensource.org/licenses/BSD-3-Clause',
		versions: [ {
			version: '3.1.1'
			depends: [],
			metadata: {
			},
			repo: 'http://emscripten.org/lib/libarchive.git',
			tag: 'emscripten_built_version_3.1.1'
		},
		{
			version: '3.1.0'
			metadata: {
			},
			repo: 'http://emscripten.org/lib/libarchive.git',
			tag: 'emscripten_built_version_3.1.0'
		} ]
	} ]

Every library lies in a git repository (`http://emscripten.org/lib/libarchive.git`), where built Emscripten variants are marked by a tag (`emscripten_built_version_3.1.0`).

### require.json
The client side information, what archive to use.
Might be downloaded at pre-stages of build or at pre-stages of runtime (late binding).

	[ {
		package_version: '0.1',
		name: 'libarchive',
		version: '3.1.1',
		license: 'BSD 3-Clause', 
		url: 'http://emscripten.org/lib' // where package.json is to be found
	} ]

This file is matched against the `package.json`. If a package is available, which matches all criteria of `require.json`, it gets downloaded and used. If not, an exception is thrown.