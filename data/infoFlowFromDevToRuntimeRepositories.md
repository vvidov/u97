[📋 Table of Contents](../toc.md)

---

# Flow of Information from Repository to Runtime Objects

You can add, recreate, and copy information from the development repository to the runtime environment using command line switches.

The following illustration shows how information flows from entities in the Development Repository to corresponding runtime objects in classic deployment.

Figure 1. Information Flow from Development Repository to Runtime Files  
![Graphical content.](../images/informationflow.jpg)

Actions that cause information to flow between entities within the Development Repository, and to entities in the Runtime Repository, are: 

  * Compiling Uniface components, signatures, and global objects 

  * Analyzing models

  * Updating USYSANA

  * Actions performed during deployment using the Uniface Run Time Manager (URMA).

Information flows to the runtime file system as a result of using the /urr and /dol command-line switches.

Compiling startup shells and Uniface components creates files with extensions .aps, .frm, .svc, and so forth, so you can deploy them directly to the runtime environment.