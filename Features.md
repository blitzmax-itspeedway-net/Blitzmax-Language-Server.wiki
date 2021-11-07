## Feature Requests
1. :x: Auto-Complete
(Functions, Methods, Globals, Consts... Locals? and Enums etc).
2. :x: Signature help
3. :x: Go to definition
4. :x: Go to references
5. :x: Workspace-wide rename of a symbol
6. :warning: Document Symbols
   1. :information_source: Currently an experimental feature
7. :x: Linting
   1. :information_source: View list of [[Linting Rules]]
8. :x: Hover
9. :x: Find References
10. :x: Document reformatting 

**Notes**
* :warning: The Outliner (Document Symbols) doesn't work so well in the base extension, so that's something I'd like to see properly updated at some point as well
  - :warning: Experimental
* :x: A "formater" that supports "on type" so that it capitalises, at least, function names correctly as you type
  - Currently collecting "rules" to be implemented
  - [[Linting Rules]]
* :warning: Code diagnostics and "quick fixes" (when using TypeScript just write any function and the LSP goes "I don't know this function, but I found it in <other file.source>, do you want me to import it?" It even looks for functions from "modules)
  - :warning: Experimental

# Features
https://code.visualstudio.com/api/language-extensions/programmatic-language-features

Features that are experimental have been listed with the argument that enables them.

*FEATURE* | *STATE* | *DETAIL*
--------- | :-: | ------- 
Lexer | :heavy_check_mark: | 
Parser | :warning: | :information_source: Some BlitzMax Syntax is not fully supported
Diagnostics | :warning:<br>-x:diag | :information_source: Experimental
Code Completion Provider | :x: | :information_source: Minor Testing Complete
Resolve Provider | :x: | 
Hovers | :x: | 
Signature Help | :x: |
Definition Provider | :x: | :information_source: Minor Testing Complete
References Provider | :x: | 
Document Highlight Provider | :x: |
Document Symbol Provider | :warning:<br>-x:docsym<br>-x:ast | :information_source: Experimental<br>:information_source: Type & Function Only
Workspace Symbol Provider | :x: |
Code Action Provider | :x: |
Codelens Provider | :x: |
Color Provider | :x: |
Document Formatting Provider | :x: | 
Document Range Formatting Provider | :x: | 
Document On-Type Formatting Provider | :x: |
Rename Provider | :x: |




