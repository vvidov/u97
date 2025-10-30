[📋 Table of Contents](../toc.md)

---

# Project

Location of the Uniface project directory created during installation.

Project=DirectoryPath

Default value:  |  C:\Users\UserAccount\Documents\Uniface Version\project (Windows) or UnifaceInstallDir\common\project  
---|---  
File section:  |  [[install]](_INSTALL__0072839B4DC1D8EE0A652493CBDC12B8.html "The \[install\] section contains information about the current installation.")  
  
## Description

This directory contains the \dbms subdirectory where the default Repository database us located, and is the default working directory. 

You can configure Uniface to use different databases or database locations using path and connector assignments, or to use a different working directory using the WorkDir setting or /dir command line switch.

**Related Information**  

[Paths and Path Assignments](pathsAndAssignments.md "A path is a named route to a resource required by the application. A path can be to a DBMS connector, a network connector, a remote server, a GUI connector, or to another path. A path assignment is a setting that maps a path to the resource. Paths can be redirected to other paths, providing flexibility in configuration.")

WorkDir

[/dir](dir.md "Specify the working directory for a Uniface application.")