[📋 Table of Contents](../toc.md)

---

# Resources Output Path ($RSO)

The location of runtime objects under development is provided by the resources output path ($RSO). This can be to the file system, or to a mixture of file system and Repository tables.

During development, all development object definitions are stored in the Repository. When they are compiled, runtime objects are generated and stored to the locations specified by the $RSO path. 

The locations that $RSO points to depend on the [$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") assignment setting. If it is absent, descriptors and global objects are located in Repository tables, and components and startup shells are compiled to the locations specified by the [FILES] section of the assignment file, or to the working directory. These are the classic locations. The compiled files are compressed using the zip algorithm.

If $RESOURCES_OUTPUT is set, all objects, including descriptors and global objects, are compiled to resource files in standardized subdirectories in the specified directory or archive file. These files are not compressed, because they are normally delivered in a UAR file, which is a zip file.

You can check how the $RSO path is configured using the /who command line switch.

## Standardized Locations for Easy Deployment

Storing all compiled objects as resource files provides a clear separation between the development objects and runtime objects of an applicationdefinitions are stored in the Repository, compiled objects are stored on the file system. This makes it easy to manage application resources in a source code control system, which relies on all application files being available on a file system.

Using resource files also makes it easy to package the application for deployment because all you need to do is copy the required resources into one or more Uniface archive files (*.uar) using the Resource Manager or a third-party zip utility.

Resource files are stored in object-specific subdirectories with fixed names and file naming conventions. This location can be a directory on the file system or a UAR file. The same directory structure is used in the UAR files when the application is deployed. For more information, see Standardized Directory Structure.

## Classic Locations

By default, the Uniface Development Environment is configured with $RSO set to a mixture of output locations, determined by the type of object:

  * Components and startup shells as files in the working directory.

  * Global objects, central Proc, contants, and variables in UOBJ.TEXT. For deployment these are moved to a UAR or DOL file.

  * Entity descriptors and component signatures in ULANA.DICT for local storage, and USYSANA.TEXT for global storage. These tables must be synchronized from time to time. For deployment they must be transferred to UAR or URR files.

This storage model is useful if you are maintaining an existing Uniface application and have an established procedure and infrastructure that is based on this model. 

![Note icon](../images/note_icon.gif)Note: For new applications, it is recommended that you use resource files.