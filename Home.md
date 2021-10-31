Welcome to the Blitzmax-Language-Server wiki!

[INSTALLATION](Home) | [FEATURES](Features)

The language server is currently unavailable to download as a package while in development, but if you want to have a sneak-peek at what is going on; then you could try compiling it yourself.

BlitzMax Language Server is written in BlitzMaxNG, so all you need are a few modules and the source code. Once compiled (in release mode), simply copy the executable into your BlitzMax/bin folder.

The language server has been developed with VSCode, but may work with other editors like vim or sublime. If you use these we would be happy to hear about your experience with it.

# Compiling the source code

Download the following modules and copy them into your BlitzMax/mod folder:
* bmx.lexer
* bmx.parser
* bmx.json

Download the source for the language server, unzip it and compile it.

Copy bls.exe (bls on Linux) to your Blitzmax/bin folder.

In VSCode, open a folder or workspace. Now open a BlitzMax source file and if you haven't already, you should install the BlitzMax vscode extension.

Please remember that the language server is pre-release and may contain bugs, test and experimental code.

If you are brave, why not head over to the [[Command Line Options]] and have a look at some of the experiment features that are available to unlock.
