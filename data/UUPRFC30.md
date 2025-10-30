[📋 Table of Contents](../toc.md)

---

# System Preferences

Set preferences for a Source Code Control System or enable the Uniface Permissions System. Uniface applies system preferences to the complete Development Environment. 

If you enable an SCCS, click Clustering to open another dialog to specify the clustering preferences.

## Preferences

Specify whether to use a Source Code Control system 

If selected, the SCCS property fields are enabled.

SCC Interface dll

Full path to the DLL file for the SCC Interface. 

Uniface tries to connect to the SCCS to check if the DLL really works. It then disconnects. If the connection fails, you are informed, but the DLL name is accepted. 

If you attempt to change Source Code Control System options while you are already connected, you are prompted to disconnect or cancel. This ensures that you do not edit the DLL name while still using the current one. 

Default project path (work area)

Default path to your SCCS projects work area. This path name should not end with a backslash (\).

Default project name

Default name of the SCCS project, as defined in the SCCS. This is required if you choose Connect at start up using default project name/path. 

If you have trouble connecting at start up due to an unknown project, try connecting to the SCCS manually. SCC systems will usually return the exact project name when you open the project, sometimes with extra text appended to the end of the project name. (You can probably delete this appended text, but refer to your SCCS documentation to be sure.) Do include any quote marks that are present.

Log data in

Location for logging information.

Specify whether to log the data to the Message frame or a File.For File, specify the file name. 

![Note icon](../images/note_icon.gif)Note: It is better to let the SCCS send its messages to a separate log file instead of to the message frame.

Connect at start up using default project name/path

Automatically connect to the SCCS at UDE startup using the Default project name and Default project path.

Allow user to change project path (work area

Enable users to change the project path when they use the Source Code Control form. 

If cleared, the Project path field on the Source Code Control form is unavailable. 

![Note icon](../images/note_icon.gif)Note: If you have not specified a default project path, you must enable users to enter the project path.

Allow user to change project name

Enable users to change the project name when they use the Source Code Control form. 

If cleared, the Project name field on the Source Code Control form is unavailable. 

![Note icon](../images/note_icon.gif)Note: If you have not specified a default project name, you must enable users to enter the project name.

Version selection for Get Copy

Preferred method for getting a copy of an object from the SCCS database.

  * Use SCCS default for selectiondirects the SCCS to use its default method (for example a simple dialog box) for selecting an object or objects for Get Copy.

  * Use History for selectionworks only for SCC stytems that support selection of objects using a History/Version browser. 

![Note icon](../images/note_icon.gif)Note: If you choose this option and your SCCS does _not_ support such a browser, or if it does not support version selection on multiple objects, you will be asked whether you would like to retrieve the latest version of the object or objects instead.

Use Permission Control

Specify whether the Permissions system should be enabled. For more information, see [Permissions System](Permissions.md "Uniface provides a Permissions System that controls the functions that are available to developers in the Development Environment. You can make sure that only developers using a certain user identification can develop specific areas of an application.").

## How to

  * [Configuring Uniface to Use the Source Code System](IntegratingAnSCCSwithUniface.md "When integrating a source code control system \(SCCS\) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files.")

**Related Information**  

[Source Code Control in Uniface](Source_code_control_in_UNIFACE.md "To manage Uniface source definitions in a source code control system, the definitions must be exported and imported under control of the Uniface SCC Interface \(SCCI\). From the Uniface Development Environment, developers can export and check in files, check out and import files to the Repository, and perform other SCCS actions.")

[Permissions System](Permissions.md "Uniface provides a Permissions System that controls the functions that are available to developers in the Development Environment. You can make sure that only developers using a certain user identification can develop specific areas of an application.")

[Uniface Preferences](PREFERENCES.md "Uniface lets you customize some aspects of the Uniface Development Environment, depending on your permissions.")

[Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.")