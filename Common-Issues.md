## Running tests
Problems that may appear while running the automatic tests

### Test coverage problem in windows
* **Problem**: Message `No coverage information was collected, exit without writing coverage information` appears while trying to run `npm test`
* **Solution**: Run `istanbul cover node_modules/mocha/bin/_mocha -- -R spec` instead

## Building
Some problems while running `npm run dist` are already documented in the [official documentation of electron-builder](https://github.com/electron-userland/electron-builder/blob/master/docs/multi-platform-build.md#linux), but some others were found:

### Error with module rabin-bindings
* **Problem**: Error: `The module '/home/andrew/Git/gaucho/node_modules/rabin-bindings/build/Release/rabin-bindings.node' was compiled against a different Node.js version`
* **Solution**: Remove `node_modules` folder and execute `npm install`