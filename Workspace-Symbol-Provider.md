
The Workspace Symbol Provider provides symbols used by all files in a workspace.

OPTION | STATE | ENABLED | NOTES
------ | :-: | :-: | ----- 
Symbols | :warning: | -x:wsym | EXPERIMENTAL<br>Some features incomplete

**Implementation State**

SYMBOL | PARSER | VISITOR | SYMBOL TABLE | NOTES 
--- | :-: | :-: | :-: | ---
Const | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
Enum Name | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: 
Field | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
For Local | :warning: | :warning: | :x: | :warning: Not parsing correctly
Function Args | :warning: | :x: | :x: | :warning: Not parsing correctly
Function Name | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: 
Global | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
Include | :warning: | :warning: | :x: | :warning: Scoping issue
Import | :warning: | :warning: | :x: | :warning: Scoping issue
Interface Name | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: 
Local | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
Method Args | :warning: | :x: | :x: | :warning: Not parsing correctly
Method Name | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: 
Struct Name | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: 
Type Name | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: 
