This document provides guidance on:
- Steps for locally Building the @thorvg/lottie-player web Library.
- Methods for testing the @thorvg/lottie-player web library.

### Generate the Wasm(WebAssembly) binary
Before proceeding with any build step, ensure that the WebAssembly (WASM) build is completed. This step is a part of the process detailed in the [Viewer Development Guide](https://github.com/thorvg/thorvg/wiki/Viewer-Development-Guide).

```sh
# Build WASM
cd ./thorvg
rm -rf ./build_wasm
./wasm_build.sh {absolute path}/emsdk/
```

Please make sure following file is generated:
- thorvg-wasm.js (a single file that includes WebAssembly glue code)


### Instructions for Building the Web Component
We can use [npm](https://www.npmjs.com/package/npm) package manager to build and package web components.

```sh
# Build library
npm run build
```
You will have these files on `./dist` folder
- `lottie-player.js` : web component for browsers
- `lottie-player.js.map` : source map for lottie-player.js
- `lottie-player.esm.js` : web component for NPM, using ECMAScript module format
- `lottie-player.esm.js.map` : source map for lottie-player.esm.js
- `lottie-player.cjs.js` : web component for NPM, using CommonJS module format
- `lottie-player.cjs.js.map` : source map for lottie-player.cjs.js
- `lottie-player.d.ts` : TypeScript type declaration file

### Local test

Build library with watch mode, then it automatically rebuilds when files changed.

```sh
# Build with watch mode
npm run build:watch

# Run local server to test (localhost:8080/example)
npx http-server ./web
```

### Test with Frontend Frameworks

Framework test might be needed so new update doesn't break library stability.

You can replace to your own library path:
```sh
cd /path/to/any/npm-project
npm uninstall @thorvg/lottie-player
npm install /path/to/thorvg/web
```

Check these examples, we're strongly recommending to test with major frameworks:
- [React](https://codesandbox.io/p/devbox/thorvg-lottieplayer-react-hkkrq3)
- [VueJS](https://codesandbox.io/p/devbox/thorvg-lottieplayer-vue-758h3l)
- [Svelte](https://codesandbox.io/p/devbox/thorvg-lottieplayer-svelte-xd4zp6)
