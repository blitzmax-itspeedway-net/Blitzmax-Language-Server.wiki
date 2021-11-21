**22/11/21**
* Added TTask.post() which calls client.pushTaskQueue()
* Added TTextDocument.isOpen:int to identify if a document is open in the client or not
* added TTextDocument.new( uri ) to create a non-open document stub
* Removed optional parameters from TTextDocument.new( uri, content, version )
* included TWorkspaceScanTask.bmx
  - Scans the workspace adding all documents

**21/11/21**
* Created Worklog and Change log pages on Wiki
* Commented out Temporary Test Progress bar in initialised method
* Language Server Protocol ENUM "MessageType" renamed "EMessageType"
* Workspace creates workspace cache folder (.bls-cache)
* Published To Github
* Changed TTask.execute() to abstract
* Fixed bug in TClient.popTaskQueue() that returned an Empty TTask instead of null when queue is empty!
* Fixed bug where notifications were being executed on arrival instead of added to the task queue. This prevented the prioritisation of events.

