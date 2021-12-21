This page will only be of interest to those of you who are following the development of the language server. It contains details of what is being worked on, testing and experimental information and issues that are encountered.

If you want to talk more about the content of the logs, please head over to the Discord chat and I'll pick up from there.

## Next Target

* Remove generics in TMessageQueue :heavy_check_mark:
  * Re-write TMessageQueue as TTaskQueue to remove generics :heavy_check_mark:
  * Move existing tasks over to new TTaskQueue :heavy_check_mark:
  * Replace TLSP_StdIO / TLSP_TCP with communication types that launch threaded tasks :heavy_check_mark:
  * Move Send/Receive from threads into Threaded tasks :heavy_check_mark:
  * Update Client-Response handler :heavy_check_mark:
  * Update TEventHandler :heavy_check_mark:
* Workspace configuration :construction: 
  * Delete TTestTask :heavy_check_mark:
  * Fix workspace/configuration message :heavy_check_mark:
  * Update Message receiver to cache sent requests and tie them to responses. :heavy_check_mark:
  * Create handler for workspace/configuration :heavy_check_mark: 
  * Identify what section(s) I need to request in workspace/configuration request :x: 
  * :lady_beetle: Fix ServerRequest message timeout bug :heavy_check_mark:
  * :lady_beetle: distribute() sends error for ServerRequest.
    - {"error":{"code":"-32603","message":"Handler failed to respond"},"id":null,"jsonrpc":"2.0"}
  * Identify "MAIN" workspace source file :x:
  * Fix diagnostics to only report SuperStrict/Strict/Framework missing in MAIN file.
* :lady_beetle: Fix bug with cancel_request that I appear to have introduced! :x:
  * Handler was previously in TMessageQueue (Depreciated)
  * Need to move it to TLanguageServer

## Current Tasks:

* Workspace/Configuration support

**REQUEST**
```
{
  "created": 12175058,
  "id": 0,
  "jsonrpc": "2.0",
  "method": "workspace/configuration",
  "params": [
    {
      "scopeUri": "file: ///"
    }
  ]
}
```
**RESPONSE**
```
{
  "error": {
    "code": -32603,
    "message": "Request workspace/configuration failed with message:  e.items is not iterable"
  },
  "id": 0,
  "jsonrpc": "2.0"
}
```
**REQUEST**
```
{
  "created": 36349039,
  "id": 1,
  "jsonrpc": "2.0",
  "method": "workspace/configuration",
  "params": [
    {
      "scopeUri": "file: ///home/si/dev/example"
    }
  ]
}
```
**RESPONSE**
```
{
  "error": {
    "code": -32603,
    "message": "Request workspace/configuration failed with message:  e.items is not iterable"
  },
  "id": 1,
  "jsonrpc": "2.0"
}
```
## Experimental support for linting
- HOW:
  - Initially this will only be keywords
  - Create linter TASK that is added as unique/low
  - Add AST.search( [tasks] ) that uses quick visitor (postboy) to create array of nodes
  - Use ast.search to find [TK_function, TK_Type etc.)
  - Lookup "CamelCase" version of the text
  - Compare with node text and linter|keywords configuration
  - send workspace/applyEdit (textedit) containing replacement text
- NOTE: Linter should really only run after you type a space, :, ( etc and check last word/line (Autocorrect)

## Logging and settings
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

