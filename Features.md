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

*FEATURE* | *ENABLED* | *BASIC* | *ADVANCED* | *NOTES*
--------- | :-: | :-: | :-: | -------
Lexer | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Parser | :heavy_check_mark: | :heavy_check_mark: | :warning: | :warning: Some BlitzMax Syntax is not fully supported
Diagnostics | :heavy_check_mark: | :warning:Experimental<br>-x:diag | :x: | :information_source: In Progress
Code Completion Provider | :warning: | :x: | :x: | :warning: Testing with "Scaremonger" and "BlitzMax"
Resolve Provider | :x: | :x: | :x:
Hovers | :x: | :x: | :x:
Signature Help | :x: | :x: | :x:
Definition Provider | :warning: | :x: | :x: | :warning: Testing only
References Provider | :x: | :x: | :x:
Document Highlight Provider | :x: | :x: | :x:
Document Symbol Provider | :heavy_check_mark: | :warning:<br>Experimental<br>-x:docsym<br>-x:ast | :x: | :information_source: Type & Function Only
Workspace Symbol Provider | :x: | :x: | :x:
Code Action Provider | :x: | :x: | :x:
Codelens Provider | :x: | :x: | :x:
Color Provider | :x: | :x: | :x:
Document Formatting Provider | :x: | :x: | :x:
Document Range Formatting Provider | :x: | :x: | :x:
Document On-Type Formatting Provider | :x: | :x: | :x:
Rename Provider | :x: | :x: | :x:




