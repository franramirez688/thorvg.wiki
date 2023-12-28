This is a build instruction for parts of [ThorVG Viewer](https://github.com/Samsung/thorvg.viewer) working on ThorVG WebAssembly code.

### Generate WebAssembly code
1. Setup [Enscripten](https://emscripten.org/docs/getting_started/downloads.html)

* We compile ThorVG to [WebAssembly](https://developer.mozilla.org/en-US/docs/WebAssembly) using Enscripten.

* You can find installation instructions from [Download and install](https://emscripten.org/docs/getting_started/downloads.html)
> Note: you may need to add one more path.
>
>`$ export PATH={absolute path}/emsdk/upstream/bin:$PATH`

2. Build ThorVG
```
# Enter ThorVG directory
$ cd ./thorvg

# If build_wasm exists, remove it
$ rm -rf ./build_wasm

# Build ThorVG using Enscripten
$ ./wasm_build.sh {absolute path}/emsdk/

# Our recommendation option in wasm_build.sh is as follows.
# meson -Db_lto=true -Ddefault_library=static -Dlog=true -Dstatic=true -Dloaders="all, ttf_beta" -Dsavers="all" -Dbindings="wasm_beta" --cross-file /tmp/.wasm_cross.txt build_wasm
```
* You will get following build results in build_wasm/src/wasm folder
  * ThorVG WebAssembly code: `thorvg-wasm.wasm`
  * JavaScript binding: `thorvg-wasm.js` 

### Test WebAssembly code

You can test the [ThorVG Viewer](https://github.com/thorvg/thorvg.viewer) with the new WebAssembly code.
```
# Prepare the thorvg viewer.
$ git clone https://github.com/thorvg/thorvg.viewer.git

# Copy the ThorVG WebAssembly code to the thorvg viewer.
$ cp ./thorvg/build_wasm/src/bindings/wasm/thorvg-wasm.* ./thorvg.viewer

# Move to the thorvg.viewer repo and run index.html on your browser
$ {absolute path}/emsdk/upstream/emscripten/emrun --browser chrome(or firefox) ./index.html
```