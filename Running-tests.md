We use `mocha` to write and run tests. Tests are located under `src/test/` (individual test files in `src/test/suite`). When they run, they will first try to find the latest version of VS Code, and download it if required.

Tests can be run from the command line or from within VS Code itself.

## Command line

From the root directory, run `npm run test`. Under the hood, this will run the command `node ./out/test/runTest.js` (defined in `package.json`)

**Note**: When running from the command line, the version of VS Code used in testing cannot already be running ([source 1](https://code.visualstudio.com/api/working-with-extensions/testing-extension#using-insiders-version-for-extension-development), [source 2](https://github.com/microsoft/vscode/issues/112793)). This situation will give an error like:
> Running extension tests from the command line is currently only supported if no other instance of Code is running.
To work around this, you can:
- use a version of VS Code that is not the latest stable (as the tests will download/use the latter); this can also be the nightly build ([VS Code Insiders](https://code.visualstudio.com/insiders/))
- exit VS Code before running the tests
- run the tests through the GUI (see below)

## GUI

