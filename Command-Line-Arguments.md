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

## Settings

| *ARG* | *STATE* | *PURPOSE* |
| ----- | :-: | --------
| +ast  | :warning:<br>Experimental | Displays AST instead of Document Symbols in Outline
| +eol  | :warning:<br>Experimental | Displays EOL nodes in the AST (disabled by default)

## Experimental Features

**These features are being tested and may contain bugs or be incomplete.**

| *ARG* | *STATE* | *PURPOSE* |
| ----- | :-: | --------
| -x:ast  | :warning:<br>Experimental | Displays AST instead of Document Symbols in Outline
| -x:docsym  | :warning:<br>Experimental | Displays Document Symbols in Outline
| -x:diag  | :warning:<br>Experimental | Provides diagnostics information
