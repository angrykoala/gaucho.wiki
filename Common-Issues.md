### Test coverage problem in windows
* **Problem**: Message `No coverage information was collected, exit without writing coverage information` appears while trying to run `npm test`
* **Solution**: Run `istanbul cover node_modules/mocha/bin/_mocha -- -R spec` instead

### Error while building spawn icn2png
* **Problem**: While building, the process fails with the message `Unhandled rejection Error: Exit code: ENOENT. spawn icns2png ENOENT`
* **Solution**: Install `icnsutils` and `graphicsmagick`