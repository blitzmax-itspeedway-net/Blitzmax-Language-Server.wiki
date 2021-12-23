Diagnostics are validations performed by the language server to identify faults in the code.

:warning: This feature is experimental and can be enabled using the "-x:diag" command line argument

**Please Note:**

Few (if any) of these diagnostics are currently implemented.

**RULE** | **STATE** | **NOTES**
-------- | :-: | ---------------
**Main File** |
Strict in Main File | ❌ | Experimental
Framework in Main file only | ❌ | Experimental
Import in Main File | :x: | Experimental
Module in main file | ❌ 
ModuleInfo in Module | ❌ 
Feature not in framework | :x: | identifies when an import is required for a module
**Whitespace** |
Empty Comment | :x: | Identifies a trailing line comment without content 
Trailing whitespace | :x: | Identifies whitespace at end of line<br>_Requires update to Lexer/parser/AST_
**Missing files**
Included file missing | :x: | Identifies if an included file does not exists
Incbin missing | ❌ | Identifies if Incbin file missing.
**Uncategorised**
TBC | :x:


