[📋 Table of Contents](../toc.md)

---

# Edit Triggers: Start-Up Shell

Enter Proc code for application-level triggers. 

You can define the following triggers:

  * [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.")

  * [Pre Request](Pre_Request.md "Trigger for handling generic processing that must be performed before activating a component operation in a web environment.")

  * [Post Request](Post_Request.md "Location for handling any global post processing.")

  * [Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")

  * [Menu (Application)](Menu.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")

  * [User Key (Application)](UserKey.md "Application-level trigger for handling the processing that should occur after a user-defined key is activated.")

  * [Switch Keyboard](SwitchKeyboard.md "Trigger for handling the processing for loading a new keyboard translation table.")

  * [Pulldown (Application)](Pulldown.md "Location for handling the processing that should occur after the structure editor function ^PULLDOWN is activated.") (avoid using except for compatibility) 

## Menu selections

  * File  ► Open open another startup shell. 

  * Editors  ► Library  ► Constants define global constants. 

  * Editors  ► Library  ► Variables define global variables. 

  * Editors  ► Library  ► Procs define global Procs. 

## Fields

  * [Structure Window](structureWindow.md "The Structure window displays the hierarchical structure of the entities, fields, labels, headers, trailers, and frames in the current component.")

  * [Trigger List](triggerList.md "This window displays a list of triggers for the object selected in the Structure window.")

  * [Tags](tagTree.md "Tags are shortcuts to Proc modules. In the Trigger Editor and Component Editor, the Tags pane lists the tags available in the current trigger. Operations, extended triggers, and entries are automatically tagged, but you can also add manual tags.")

## How to

[Define a Startup Shell](definingStartupShells.md "A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.")

**Related Information**  

[Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.")