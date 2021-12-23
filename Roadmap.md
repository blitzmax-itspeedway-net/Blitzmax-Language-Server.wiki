1. Outline Language Server - 100%
2. AST
  - Lexer - 100%
  - Parser - 90%
  - AST - 100%
3. Documents
  - Document Scanner - 100%
  - Document Symbols - 100%
  - onOpen/onClose - 100%
  - onChange - 100%
4. Workspace Support
  - Workspace scanner - 100%
  - Workspace symbols - 100%
  - Workspace config - 50% 🐞 
    - Identify "Main" file - 0%
5. Module Support - 0%
  - Module scanner - 0%
  - Module symbols - 0%
6. Diagnostics - 10% - Experimental
  - Outline messaging - 100%
  - Main file diagnosis
    - **Need workspace config to continue**
    - strict/superstrict detection
    - framework / module support
    - import support
    - missing import suggestions
  - Missing included files - 0%
  - Unknown symbols - 0%
    - **Need module symbols first**
7. Features
  - **Waiting on Module Symbols**
    - Autocomplete
    - Hover
    - Signature Help
    - Go to definition
8. Linting - 0%
9. Better Roadmap !

Test | State | Notes
---- | ----- | -----
**Outline Language Server** | 🟩🟩🟩🟩🟩 | V0.1, 2021
**AST**<br>* Lexer<br>* Parser | <br>🟩🟩🟩🟩🟩<br>🟩🟩🟩🟩⬛| 90%
**Documents**<br>Document Scanner<br>Document Symbols<br>onOpen/onClose<br>onChange | 🟩🟩🟩🟩🟩 | 100%
**Workspaces**<br>Workspace scanner<br>Workspace symbols<br>Workspace config<br>Identify "Main" file | <br>🟩🟩🟩🟩🟩<br>🟩🟩🟩🟩🟩<br>🟩🟩🟩🟩🟥<br>⬛⬛⬛⬛⬛ | <br>100%<br>100%<br>🐞<br>0%
**Module Support**<br>Module scanner<br>Module symbols | <br>⬛⬛⬛⬛⬛<br>⬛⬛⬛⬛⬛ | 🚧 In progress
**Features**<br>Autocomplete<br>Hover<br>Signature Help<br>Go to definition | <br>⬛⬛⬛⬛⬛<br>⬛⬛⬛⬛⬛<br>⬛⬛⬛⬛⬛<br>⬛⬛⬛⬛⬛ | <br><br>Experimental<br><br><br>
**Diagnostics** | ⬛⬛⬛⬛⬛ |
**Linting** | ⬛⬛⬛⬛⬛ |