[📋 Table of Contents](../toc.md)

---

# Source Code Control

Manage files in a third-party source code control system (SCCS). 

It has its own menus and menu options that enable you to connect and disconnect from the SCCS, to open and close a project, to check files in and out, and to perform other actions on the files. 

The available actions and their behavior depend on the SCCS you are using and on the current context. Some actions are not supported by all SCC systems, and some are only partially supported. Some actions work only on files in a specific state. Some SCCSs perform the action without any visible feedback.

## Buttons

  * Open Project / Close Projectopen or close the SCCS project specified in the Project name . This button toggles between Open Project and Close Project, depending on the current state of the project. 

  * Retrieveselect source files to be listed on this form. If no project is open, this button is unavailable.

## Menus

  * File Menu (Source Code Control)

  * Edit Menu (Source Code Control)

## Fields

The project information and permissions to edit these fields are defined in the System Preferences form. Fields are disabled if users are not allowed to change the project or name.

  * Project namename of the SCCS project. This field is disabled if users are not allowed to change the project name.

  * Project pathfull path and name of the project work area, which is the directory where both Uniface and the SCCS place files. Some SCC systems support subdirectories here, but they must be created within the SCCS. 

  * Useruser name used to connect to the SCCS

  * Source fileslist of retrieved source files associated with the project. Selected files in the list can be worked on using the Edit menu options. 

State in the file list:

    * freeavailable for check out. Depending on the SCCS, it is _not_ any of the following: invalid, deleted, checked out, checked out by other, checked out exclusively, multiple-checked out, or locked. 

    * in usedepending on the SCC, it is one of: checked out by other, checked out exclusively, or multiple-checked out. 

## How to

  * To specify the default project information, choose Utilities Preferences System.

  * [Connecting to the Source Code Control System](ConnectingToSCCS.md)

  * Working With Files in a Source Code Control System

**Related Information**  

[SCCI Errors](SCCI_errors.md "The Uniface SCCI is an interface to your choice of source code control system \(SCCS\), it allows actions to be performed on sources without first checking the current state of the source.")