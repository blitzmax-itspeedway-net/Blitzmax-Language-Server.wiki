## Feature Requests
1. :x: Auto-Complete
(Functions, Methods, Globals, Consts... Locals? and Enums etc).
2. :x: Signature help
3. :x: Go to definition
4. :x: Go to references
5. :x: Workspace-wide rename of a symbol
6. :heavy_check_mark: Document Symbols
7. :x: Linting
   1. :information_source: View list of [[Linting Rules]]
8. :x: Hover
9. :x: Find References
10. :x: Document reformatting 

### Other Requests
* :heavy_check_mark: The Outliner (Document Symbols) doesn't work so well in the base extension, so that's something I'd like to see properly updated at some point as well
* :x: A "formater" that supports "on type" so that it capitalises, at least, function names correctly as you type
  - Currently collecting "rules" to be implemented
  - [[Linting Rules]]
* :warning: Code diagnostics and "quick fixes" (when using TypeScript just write any function and the LSP goes "I don't know this function, but I found it in <other file.source>, do you want me to import it?" It even looks for functions from "modules)
  - :warning: Experimental
* :x: Add an option to not show the prefix in the outline view. For example a method called "Convert" would not be displayed as "Method Convert()", but simply as "Convert()" - **GWRon**
  - Will make this an option to hide all prefixes :x:
* :x: id say "constructor" is better than "method" but "new" alone would also be enough, same with "delete" **FireballStarfish**
  - Will make this an option to hide "Constructor"/"Destructor" prefixes. :x:

# Features
https://code.visualstudio.com/api/language-extensions/programmatic-language-features

Features that are experimental have been listed with the argument that enables them.

*FEATURE* | *VSCODE* | *STATE* | *DETAIL*
--------- | :-: | :-: | ------- 
Lexer | n/a | :heavy_check_mark: | 
Parser | n/a | :heavy_check_mark: | :information_source: Some BlitzMax Syntax is not fully supported
[[Diagnostics]] | n/a | :warning:<br>-x:diag | :information_source: Experimental
Code Completion Provider |  | :x: | :information_source: Minor Testing Complete
Resolve Provider | | :x: | 
Hovers | | :x: | 
Signature Help | |  :x: | [VScode Walkthrough](https://docs.microsoft.com/en-us/visualstudio/extensibility/walkthrough-displaying-signature-help?view=vs-2022)
Definition Provider | F12 | :x: | :information_source: Minor Testing Complete
References Provider | Shift+F12 | :x: | 
Document Highlight Provider | | :x: |
[[Document Symbol Provider]] | Ctrl-T | :heavy_check_mark: | Support for enum, function, interface, include, import, method, struct and type
[[Workspace Symbol Provider]] | | :warning:<br>-x:wsym | :information_source: Experimental
Code Action Provider | | :x: |
Codelens Provider | | :x: |
Color Provider | | :x: |
Document Formatting Provider | | :x: | 
Document Range Formatting Provider | | :x: | 
Document On-Type Formatting Provider | | :x: |
Rename Provider | | :x: |




