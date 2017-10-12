## Running tests
### Test coverage problem in windows
* **Problem**: Message `No coverage information was collected, exit without writing coverage information` appears while trying to run `npm test`
* **Solution**: Run `istanbul cover node_modules/mocha/bin/_mocha -- -R spec` instead

## Building
### Error while building deb: spawn icn2png
* **Problem**: While building, the process fails with the message `Unhandled rejection Error: Exit code: ENOENT. spawn icns2png ENOENT`
* **Solution**: Install `icnsutils` and `graphicsmagick`

### Error building rpm: Missing 'rpmbuild'
* **Problem**: Message `Need executable 'rpmbuild' to convert dir to rpm` while building with rpm
* **Solution**: Install `rpm` package