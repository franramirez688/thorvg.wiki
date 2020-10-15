This is a build instruction for parts of [ThorVG Viewer](https://github.com/Samsung/thorvg.viewer) working on ThorVG WebAssembly code.

### Generate WebAssembly code
1. Setup [Enscripten](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Emscripten)

* We compile ThorVG to WebAssembly using [Enscripten](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Emscripten).

* You can find installation instructions from [Download and install](https://emscripten.org/docs/getting_started/downloads.html)
> Note: you may need to add one more path.
>
>`$ export PATH={absolute path}/emsdk/upstream/bin:$PATH`

2. Build ThorVG
```
# Enter ThorVG directory
$ cd ./thorvg

# If builddir_wasm exists, remove it
$ rm -rf ./build_wasm

# Build ThorVG using Enscripten
$ ./wasm_build.sh {absolute path}/emsdk/
```
* You will get following build results in build_wasm/src folder
  * ThorVG WebAssembly code: `thorvg-wasm.wasm`
  * JavaScript binding: `thorvg-wasm.js` 

### Test WebAssembly code

1. You can check WebAssembly code
```
# Enter ThorVG WebAssembly code build result directory
$ cd ./thorvg/build_wasm/src/

# Run index.html on your browser
$ emrun --browser chrome(or firefox) ./index.html
```
2. You can also check WebAssembly code on [ThorVG Viewer](https://github.com/Samsung/thorvg.viewer)
```
# Clone ThorVG viewer
$ git clone https://github.com/Samsung/thorvg.viewer

# Enter ThorVG viewer
$ cd ./thorvg.viewer

# Copy ThorVG WebAssembly code build result
$ cp {path to thorvg}/build_wasm/src/thorvg-wasm.* ./

# Run index.html on your browser
$ emrun --browser chrome(or firefox) ./index.html
```