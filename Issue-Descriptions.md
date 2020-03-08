# Issue Descriptions

## Issue #1 - [Fix strongbox-web-ui installation in Windows](https://github.com/strongbox/strongbox/issues/1690)

The web UI component of the Strongbox system [(strongbox-web-ui)](https://github.com/strongbox/strongbox-web-ui/) was not building properly in Windows operating systems. This component is configured to, after the execution of `npm install`, execute 3 scripts, one of which (patch-antlr4) replaces the occurrences of `var fs = ...` with `var fs = false` in a couple of files (`node_modules/antlr4/CharStreams.js` and `node_modules/antlr4/FileStream.js`). The script was using hardcoded Linux/Unix, which was leading to errors when the patch-antlr4 script was executed in a Windows environment.

**Source Code Files**:

* `package.json` - specifically line 25, which defines what is executed in the patch-antlr4 script;
* `tools/update-webdriver.js` - no code was changed, but the file was moved to a new `tools` folder created in the root path of the strongbox-web-ui-repository at the request of the repository owner in the issue;
* `tools/antlr4-patch.js` - this file was created to replace the occurrences of `var fs = ...` with `var fs = false` in the files mentioned in the description above. This is the script that is now called by the patch-antlr4 script in `package.json`.

**WIP: Design of the Fix**

**Fix Source Code**: `antlr4-patch.js` file was created inside the new `tools` folder. This file uses the NPM package [replace-in-file](https://www.npmjs.com/package/replace-in-file) to replace portions of text in one or more files. In this case in particular, it replaces the occurrences of `var fs = ...` with `var = false` in two files: `node_modules/antlr4/CharStreams.js` and `node_modules/antlr4/FileStream.js`.

![antlr4-patch.js](https://i.imgur.com/eDB5xg5.png)

This fix was then submitted and approved in [this pull request](https://github.com/strongbox/strongbox-web-ui/pull/34)