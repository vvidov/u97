[📋 Table of Contents](../toc.md)

---

# Support for open and close Proc Statements

DBMS connectors fully support the open and close Proc instructions. 

  * The open instruction opens the relevant path and attempts to log on to the database. 

  * The close instruction closes all tables and logs off from the database, shutting down that path. 

![Note icon](../images/note_icon.gif)Note: The open and close statementes are not supported for the SEQ connector for sequential files.

**Related Information**  

open

[close](close.md "Log off from the specified path or from all paths.")

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

Database Access on SEQ