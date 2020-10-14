This is a build instruction for ThorVG Viewer.

### Generate WebAssembly code
1. Setup [Enscripten](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Emscripten)

* ThorVG Viewer works on ThorVG WebAssembly code.
* We compile ThorVG to WebAssembly using [Enscripten](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Emscripten).
> Note: you may need to add one more path.
>
>`$ export PATH={absolute path}/emsdk/upstream/bin:$PATH`

2. Build ThorVG

```
# Enter ThorVG directory
$ cd thorvg

# If builddir_wasm exists, remove it
$ rm -rf build_wasm

# Build ThorVG using Enscripten
$ ./wasm_build.sh {absolute_path}/emsdk/
```