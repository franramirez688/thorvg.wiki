This is a build instruction for the thorvg web viewer.

### Generate WebAssembly code
1. Setup [Enscripten](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Emscripten)

* The thorvg web viewer is working on the thorvg WebAssembly code.
* We compile thorvg into WebAssembly using [Enscripten](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Emscripten).
> Note: you could need to add one more path
>
>`$ export PATH={absolute path}/emsdk/upstream/bin:$PATH`

2. Build thorvg

```
# Enter thorvg directory
$ cd thorvg

# If builddir_wasm exists, remove it
$ rm -rf build_wasm

# Build thorvg using Enscripten
$ ./wasm_build.sh {absolute_path}/emsdk/
```







