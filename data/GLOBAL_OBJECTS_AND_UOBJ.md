[📋 Table of Contents](../toc.md)

---

# Global Objects Storage

All Uniface object definitions, including those for global objects, are stored in the Repository. When compiled, they are stored as resource files in the location specified by the $RESOURCES_OUTPUT assignment setting. This location is then also used for testing and debugging components.

![Note icon](../images/note_icon.gif)Note: It is possible to compile directly to a UAR file, but this has a performance penalty and is not recommended.

To optimize performance in a deployed application, compiled global objects are stored in UAR file. You can define the contents and generate UAR files in the Development Environment, or create and manipulate UAR files using the Uniface Resource Manager (urm). For more information, see [Define and Create UAR Files in the Development Environment](Define_the_Deployment_Archive_file.md "Before deploying a Uniface application, you need to create a Uniface Archive \(UAR\) file containing the runtime files.") and Resource Manager.. 

Storing global objects as resource files makes it easy to distribute applications in a modular fashion. They are visible as separate objects and can be put into different UAR files. For example, you can put the global objects belonging to a subsystem in the same UAR as the other components of that subsystem.

## UOBJ and DOL Files

If you plan to deploy your application using the classic deployment mechanism, you can reconfigure Uniface to compile global objects to the UOBJ.TEXT entity on the $UUU path. For more information, see Reconfigure Uniface for Classic Deployment.

Prior to deploying the application, the compiled objects can then be copied to uobj.dol (for classic deployment). For more information, see Create or Update the DOL File.

If you have reconfigured Uniface to use classic deployment resources, UOBJ serves as an intermediate location for global objects during development and testing. Uniface searches for global objects in UOBJ instead of in the DOL file in the following circumstances: 

  * When $SEARCH_OBJECT is set to dbms_first or dbms_only in your application assignment file.

  * When testing components in the Uniface test mode. For more information, see /tst.

When it is time to package and deploy your application, you need to generate the uobj.dol file. .

**Related Information**  

$SEARCH_OBJECT