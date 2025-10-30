[📋 Table of Contents](../toc.md)

---

#  Open and Close a SCCS Project

Files in a source code control system (SCCS) are organized by project. The project must be created directly in the SCCS; it cannot be created from Uniface. 

You need to open a project before you can perform any actions on files maintained in the SCCS. You need to close a project if you want to change the source code control preferences (for example, to specify a new default project file).

To open and close projects:

  1. Choose File ► Open project, or click the Open Project button.

The project name, project path, and user name are displayed.

Most SCCSs show a native screen and ask for additional information. For example:

     * PVCS prompts to select a project from a list, then the PVCS screen closes.

     * Synergy prompts for login the first time; other times, it prompts to select a project from the presented list. It opens the project in its own screen, and stays open and on the Microsoft Windows task bar.

  2. Click Close Project , or choose File ► Close project.

The list of files is cleared and the Close Project button changes to Open Project. The project name, path, and user name can be edited only when the project is closed (that is, if you have permission to do so).

However, most SCC systems do not react to this instruction. You will need to close the project in the SCC separately.