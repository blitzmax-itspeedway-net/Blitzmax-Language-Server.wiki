## Adding Command Line Arguments
* From main menu, select File | Preferences > Settings
* Select "User" tab
* Expand the section titled "Extensions"
* Select BlitzMax
* Scroll down to find the section Lsp:args
* Click "Edit in settings.json"

Within the settings file, locate the key "blitzmax.lsp.path" and add a new key below it to look something like this:
```
   "blitzmax.lsp.path": "./bin/bls",
   "blitzmax.lsp.args": [
    "-o:ast", "-o:eol"
    ],
```
(Don't forget to make sure all the comma's line up)

Settings can also be combined. The above example can also be configured like this:
```
   "blitzmax.lsp.args": [
    "-o:ast,eol"
    ],
```

## Settings

| *ARG* | *STATE* | *PURPOSE* |
| :-: | :-: | --------
| -o:ast | :heavy_check_mark: | Displays AST instead of Document Symbols in Outline<br>:warning: Some nodes incomplete
| -o:eol  | :heavy_check_mark: | Displays EOL nodes in the AST (disabled by default)
| -o:notype | :warning:<br>Experimental | Do not display the node type in Outline.

## Experimental Features
**These features are being tested and may contain bugs or be incomplete.**

| *ARG* | *STATE* | *PURPOSE* |
| :-: | :-: | --------
| -ast  | :information_source: | DEPRECIATED - Please use _**-o:ast**_
| -eol  | :information_source: | DEPRECIATED - Please use _**-o:eol**_
| -x:diag  | :warning:<br>Experimental | Provides diagnostics information
| -x:wsym  | :warning:<br>Experimental | Provides workspace symbols
