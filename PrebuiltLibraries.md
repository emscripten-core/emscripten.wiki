This page should outline the idea of making prebuilt (common) libraries available to _Emscripten_ users.

### Rough idea
Provide commonly used libraries.

### Pro
* Less compile time for users
* Libraries patched to compile for Emscripten

### Contra
* Might not fit every usage scenario
* Library has to be available via sourcecode

### Challenges
* Create a solution, which matches most use cases
* Handle library license
* Which version of LLVM to use?
* How to handle multiple compiler flags?

# Proposal 1
Format inspired by [deb package format](http://en.wikipedia.org/wiki/Deb_(file_format))

## Configuration files

#### package.json
Server file for which libraries are avialable and where from. Includes various versions.

	{
		package_version: '0.1',
		name: 'libarchive'
		[ {
			version: '3.1.1'
			metadata: {
			},
			repo: 'http://emscripten.org/lib/libarchive',
			tag: 'emscripten_built_version_3.1.1'
		},
		{
			version: '3.1.0'
			metadata: {
			},
			repo: 'http://emscripten.org/lib/libarchive',
			tag: 'emscripten_built_version_3.1.0'
		}
	}

### require.json
The client side information, what archive to use.
Might be downloaded at pre-stages of build or at pre-stages of runtime (late binding).

	{
		package_version: '0.1',
		name: 'libarchive',
		version: '3.1.1',
		url: 'http://emscripten.org/lib' // where package.json is to be found
	}