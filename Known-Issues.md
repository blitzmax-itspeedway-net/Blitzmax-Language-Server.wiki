:warning: Please remember that the Blitzmax Language Server is not fully operational and most of the features are experimental.

**FEATURES**
* Diagnostics
  - Experimental feature
  - Further work is required to add decent messages
* Outline (Document Symbols)
  - AST view is incomplete
* Workspace Symbols 
  - Experimental feature
  - FOR LOCAL assignments are not included
  - Method/Function arguments are not included

**FUNCTIONALITY**
* Progress Bars do not work.
* Shutdown messages are not always send and can cause language server to remain open.
* Client does not send a workDone token during Initialise.
  - See: https://github.com/microsoft/language-server-protocol/issues/904