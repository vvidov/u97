[📋 Table of Contents](../toc.md)

---

# Using a Source Code Control System in Uniface

Once Uniface has been configured to work with a source code control system (SCCS), you can access the SCCS functionality from within Uniface. For example, you can open and close projects and check source files in and out. Other functionality may also be available, depending on the SCCS.

You can directly access the SCCS functionality from the various Uniface editors via the Utilities ► Source Code Control menu, enabling you to check definitions in and out of the SCCS as required. 

The Source Code Control form gives access to the SCCS for actions on individual or multiple files. It works with files, not with Uniface Repository objects. If you close the Source Code Control form, the current state and file list is preserved as long as the Uniface Development Environment is running.

Depending on the SCCS used, an action can result in a visible reaction of that system. For example, it might prompt for more information or show its own status screen. Some SCCSs perform the action without any visible feedback.

Depending on the options specified in the System Preferences form, including the automatic connection option and the permissions for users to change the project name and project path, you might not have all the functionality listed here.

  * [Installing and Configuring the Source Code Control System](InstallSCCI.md)

  * [Configuring Uniface to Use the Source Code System](IntegratingAnSCCSwithUniface.md "When integrating a source code control system \(SCCS\) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files.")

  * [Connecting to the Source Code Control System](ConnectingToSCCS.md)

  * [Open and Close a SCCS Project](OpenAndCloseSCCSProjects.md "Files in a source code control system \(SCCS\) are organized by project. The project must be created directly in the SCCS; it cannot be created from Uniface.")

  * [Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")

  * Working With Files in a Source Code Control System

**Related Information**  

[Source Code Control in Uniface](Source_code_control_in_UNIFACE.md "To manage Uniface source definitions in a source code control system, the definitions must be exported and imported under control of the Uniface SCC Interface \(SCCI\). From the Uniface Development Environment, developers can export and check in files, check out and import files to the Repository, and perform other SCCS actions.")

[SCCI Errors](SCCI_errors.md "The Uniface SCCI is an interface to your choice of source code control system \(SCCS\), it allows actions to be performed on sources without first checking the current state of the source.")