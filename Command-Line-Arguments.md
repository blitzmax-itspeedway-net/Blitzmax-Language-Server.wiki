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
    "-x:ast", "-x:docsym"
    ],
```
(Don't forget to make sure all the comma's line up)

**PLEASE NOTE**  
You must close your workspace and re-open it again to re-launch the Language server with new command line arguments.

## Settings

| *ARG* | *STATE* | *PURPOSE* |
| :-: | :-: | --------
| -ast  | :heavy_check_mark: | Displays AST instead of Document Symbols in Outline<br>:warning: Some nodes incomplete
| -eol  | :heavy_check_mark: | Displays EOL nodes in the AST (disabled by default)

## Experimental Features

**These features are being tested and may contain bugs or be incomplete.**

| *ARG* | *STATE* | *PURPOSE* |
| :-: | :-: | --------
| -x:diag  | :warning:<br>Experimental | Provides diagnostics information
