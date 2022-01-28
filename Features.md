## Feature Requests
1. :x: Auto-Complete
(Functions, Methods, Globals, Consts... Locals? and Enums etc).
2. :construction: Signature help :warning: Experimental
3. :x: Go to definition
4. :x: Go to references
5. :x: Workspace-wide rename of a symbol
6. :heavy_check_mark: Document Symbols
7. :x: Linting
   1. :information_source: View list of [[Linting Rules]]
8. :construction: Hover :warning: Experimental
9. :x: Find References
10. :x: Document reformatting 
11. :x: Code snippets (including custom ones)
    - will be part of auto correct

### Other Requests
* :heavy_check_mark: The Outliner (Document Symbols) 
* :x: A "formatter" that supports "on type" so that it capitalises, at least, function names correctly as you type
  - Currently collecting "rules" to be implemented
  - [[Linting Rules]]
* :warning: Code diagnostics and "quick fixes" (when using TypeScript just write any function and the LSP goes "I don't know this function, but I found it in <other file.source>, do you want me to import it?" It even looks for functions from "modules)
  - :warning: Experimental
* :x: Add an option to not show the prefix in the outline view. For example a method called "Convert" would not be displayed as "Method Convert()", but simply as "Convert()" - **GWRon**
  - Will make this an option to hide all prefixes :x:
    - Added argument -o:notype in preparation for this
* :x: id say "constructor" is better than "method" but "new" alone would also be enough, same with "delete" **FireballStarfish**
  - Will make this an option to hide "Constructor"/"Destructor" prefixes. :x:
    - Added argument -o:desc in preparation for this

# Features
https://code.visualstudio.com/api/language-extensions/programmatic-language-features

Features that are experimental have been listed with the argument that enables them.

*FEATURE* | *VSCODE* | *STATE* | *DETAIL*
--------- | :-: | :-: | ------- 
Lexer | n/a | :heavy_check_mark: | 
Parser | n/a | :heavy_check_mark: | :information_source: Some BlitzMax Syntax is not fully supported
[[Diagnostics]] | n/a | :warning:<br>-x:diag | :information_source: Experimental
Code Completion Provider |  | :warning:<br>-x:compl | :information_source: Experimental<br>:information_source: Minor Testing Complete
Resolve Provider | | :x: | 
[[Hover Provider]] | | :warning:<br>-x:hover | :information_source: Experimental
[[Signature Help]] | | :warning:<br>-x:sighelp | :information_source: Experimental<br>[VScode Walkthrough](https://docs.microsoft.com/en-us/visualstudio/extensibility/walkthrough-displaying-signature-help?view=vs-2022)
Definition Provider | F12 | :warning:<br>-x:def | :information_source: Minor Testing Complete
References Provider | Shift+F12 | :x: | 
Document Highlight Provider | | :x: |
[[Document Symbol Provider]]<br>(Outline View)| Ctrl-T | :heavy_check_mark: | Support for enum, function, interface, include, import, method, struct and type
[[Workspace Symbol Provider]] | | :warning:<br>-x:wsym | :information_source: Experimental
Code Action Provider | | :x: |
Codelens Provider | | :x: |
Color Provider | | :x: |
Document Formatting Provider | | :x: | 
Document Range Formatting Provider | | :x: | 
Document On-Type Formatting Provider | | :x: |
Rename Provider | | :x: |




