
The Document Symbol Provider provides the Outline view and Breadcrumbs within the IDE.

OPTION | STATE | ENABLED | NOTES
------ | :-: | :-: | ----- 
Outline View | :heavy_check_mark: | :heavy_check_mark: | 
AST View | :warning: | -x:ast | Some features incomplete

**Implementation State**

NODE | PARSER | VISITOR | OUTLINE | AST
--- | :-: | :-: | :-: | :-:
COMMENT | :heavy_check_mark: | :heavy_check_mark: | n/a | :heavy_check_mark:
EOL |  :heavy_check_mark: | :heavy_check_mark: | n/a | :heavy_check_mark:
OPTIONAL | :heavy_check_mark: | :x: | n/a | :x:
PROGRAM	| :heavy_check_mark: | :heavy_check_mark: | n/a | n/a
SKIPPED | :heavy_check_mark: | :x: | n/a | :x:
Const | :heavy_check_mark: | :x: | n/a | :x:
End | :heavy_check_mark: | :x: | n/a | :x:
Enum | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Field | :heavy_check_mark: | :x: | n/a | :x:
For | :heavy_check_mark: | :x: | n/a | :x:
Framework | :heavy_check_mark: | :x: | n/a | :x:
Function | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Global | :heavy_check_mark: | :x: | n/a | :x:
Import | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Include | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Interface | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:	
Local | :heavy_check_mark: | :x: | n/a | :x:
Method | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Module | :heavy_check_mark: | :x: | n/a | :x:
ModuleInfo | :heavy_check_mark: | :x: | n/a | :x:
Remark | :heavy_check_mark: | :x: | n/a | :x:
Repeat | :heavy_check_mark: | :x: | n/a | :x:
Strict | :heavy_check_mark: | :x: | n/a | :x:
Struct | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:		
SuperStrict | :heavy_check_mark: | :x: | n/a | :x:
Type | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
While | :heavy_check_mark: | :x: | n/a | :x: