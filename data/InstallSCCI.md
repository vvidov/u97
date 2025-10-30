[📋 Table of Contents](../toc.md)

---

# Installing and Configuring the Source Code Control System

  1. Install a source code control system (SCCS) that supports the Source Code Control Interface (SCCI).

Make a note of the name of the DLL that implements the SCCI. Usually the name has scc in it, for example ccm_scc.dll. You will need to supply this name when you specify system preferences for the SCCS.

  2. Create a project in the SCCS using its own manager.

Make a note of the name of the project. 

  3. If the SCCS supports subdirectories, and you want to use them, create them in the manager. 

You can refer to subdirectories in the SCC dialogs, but you cannot create them there. 

  4. Optionally, create a log file for the SCCS.

For most SCCSs, it is better to let it send messages to a separate log file instead of to the message frame. When you specify system preferences for the SCCS, you specify this log files name.