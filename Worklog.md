This page will only be of interest to those of you who are following the development of the language server. It contains details of what is being worked on, testing and experimental information and issues that are encountered.

If you want to talk more about the content of the logs, please head over to the Discord chat and I'll pick up from there.

**Next Target**
* Workspace symbols (Not just file symbols)
  - Create workspace cache folder ".bls-cache" :heavy_check_mark: 
  - Create workspace cache file ".bls-cache/workspace.cache" (SQlite) :heavy_check_mark:
  - On workspace open/add etc: Create TASK to scan all files in the folder :heavy_check_mark:
  - Add/update files in cache :heavy_check_mark:
  - Strip out deleted file data :heavy_check_mark:
  - Identify changed files from filedate, size and checksum :heavy_check_mark:
  - Parse changed files and create AST :heavy_check_mark:
    - extract symbols :heavy_check_mark: 
    - save to cache :heavy_check_mark: 
  - Create argument to enable experimental document symbols :heavy_check_mark:
  - Enable workspace symbol provider capability (Experimental) :heavy_check_mark: 
  - :x: ISSUE - NOT GETTING workspace/symbols messages from client!!!
  - Create workspace symbol event handler :x:
  - onChange/onSave should also update the cache :x:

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

### Current Tasks:
* TSymbolTable: Add visitor :heavy_check_mark: 
- TWorkspaceCache: create local filelist so it doesn't have to go to disk each time
* TWorkspaceCache: Add Symbol support to cache :heavy_check_mark:
* Populate cache "symbols" table :heavy_check_mark:
* Enable experimental document symbols ::heavy_check_mark:
* Add workspaceSymbol capability :heavy_check_mark:
* Delete TTestTask :x:

**ISSUES**:
* Not receiving workspace symbol messages from client...!
* textDocument/documentSymbol taking 11 seconds because I am parsing workspace
  - Need a progress bar
  - textDocument/documentSymbol message doesn't contain workdone token
  - Added to capability but still doesn't send one!
* initialise doesn't send a workDone token 
  - 22/11/21, it appears that workdone tokens are not sent in initialise event unless they are enabled in the client using progressOnInitialization client option.
  - See: https://github.com/microsoft/language-server-protocol/issues/904

### TEST-SYMBOL-TABLE
- Create symbol table visitor
- Support for function, method, struct, interface, type and enum
- Added Const, Field, Global and Field

### Test UNIQUE/ PRIORITY tasks
- HOW: 
  - Update queue to insert based on priority :heavy_check_mark: 
  - Update queue to support unique messages :heavy_check_mark: 
  - Create a test TASK type :heavy_check_mark:
  - Add it as a unique/low after every onChange event :heavy_check_mark:
  - Check logs that it only runs once after all the onchange events :heavy_check_mark:

### Add support for Progress bar
- 17/11/21
  - :question: Added dummy progress bar during initialise but it does nothing!
- 21/11/21
  - Commented out the test progress bar until I have more info.

		
### Add support for outline|noprefix (noname) to Outline
- 20/11/21:
  - Added to arguments.json -o:notype (outline|notype)
  - :x: Missing from outline code

### Add support for linting
- HOW:
  - Initially this will only be keywords
  - Create linter TASK that is added as unique/low
  - Add AST.search( [tasks] ) that uses quick visitor (postboy) to create array of nodes
  - Use ast.search to find [TK_function, TK_Type etc.)
  - Lookup "CamelCase" version of the text
  - Compare with node text and linter|keywords configuration
  - send workspace/applyEdit (textedit) containing replacement text
- NOTE: Linter should really only run after you type a space, :, ( etc and check last word/line (Autocorrect)



### Logging and settings
* Settings
  I cannot get this to work:
  https://code.visualstudio.com/api/language-extensions/language-server-extension-guide#using-configuration-settings-in-the-server

## Generics
* I'm using generics in TMessageQueue and I need to replace them with TList or TMap.

## Potential EXIT issue:
14/11/21: It appears from the log that the application is quitting on Shutdown rather than Exit as I never receive the exit command and VSCODE reports an issue
```
[Trace - 09:16:27] Sending request 'textDocument/documentSymbol - (14)'.
[Error - 09:16:27] Connection to server is erroring. Shutting down server.
[Trace - 09:16:27] Sending request 'shutdown - (15)'.
[Trace - 09:16:27] Received notification 'textDocument/publishDiagnostics'.
[Trace - 09:16:27] Received response 'textDocument/documentSymbol - (14)' in 113ms.
[Trace - 09:16:27] Received response 'shutdown - (15)' in 172ms.
[Trace - 09:16:27] Sending notification 'exit'.
Error reading from stream

14-11-2021 09:16:27 DEBG TLSP_Stdio.getRequest() received 45 bytes
14-11-2021 09:16:27 DEBG - ID:      15
14-11-2021 09:16:27 DEBG - METHOD:  shutdown
14-11-2021 09:16:27 DEBG - TYPE:    REQUEST
14-11-2021 09:16:27 DEBG TClient.SendMessage()
{"id":"15","jsonrpc":"2.0","result":null}
14-11-2021 09:16:27 DEBG TLSP.SenderThread is awake
14-11-2021 09:16:27 DEBG TLSP.SenderThread going To sleep
14-11-2021 09:16:27 INFO Running Exit Procedure
```

### Outline view
The outline view is production ready, but there are a lot of features that will be added later.
The AST view is currently incomplete and needs a little work. This is a low priority at the moment as it's really only used by the developers at the moment.

This is the state of implementation:

OUTLINE | PARSER | VISITOR | OUTLINE | AST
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

