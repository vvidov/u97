[📋 Table of Contents](../toc.md)

---

# Correct Object Validation State

Each object in the archive list has an icon to the left indicating its current validation state. An object is valid if it is located in the correct locations for successful deployment.

When generating a deployment archive, Uniface looks in the appropriate locations and logs all objects for which the compiled version does not exist. Depending on the object, it may look on the local file system, ULANA, USYSANA, and UOBJ.

Creation of the UAR file does not stop if one or more objects cannot be foundthe program displays how many objects have been added to the archive; you can find more information in the message frame.

The validation state glyphs for an object can be:

  * Red Xobject is not valid or is not in the required locations for correct deployment.

  * Green check markobject is valid and is in its proper or required location. 

  * Question markobjects state cannot be determined, as in the case of files accessed over TCP.

  1. Move the mouse cursor over an icon to display a tool tip with information about whether the object was found in the appropriate locations.

The locations checked for compiled objects depend on the type of object and the way in which the Development Environment is configured, specifically the $RSO path. Use the /who command switch to check this.

Compiled Object | Standard Location | Classic Location | Comments  
---|---|---|---  
Compiled startup shells and components | Location specified by [$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") | Location specified by [FILES] | Files with the standard Uniface file extensions (*.aps, *.frm, *.svc, etc.)  
Global objects | UOBJ.TEXT  | Compiled objects in DOL files are not available for distribution.  
DTDs, signature descriptors, and entity descriptors | USYSANA.TEXT. |   
Analyzed entities (initial data) | ULANA.DICT.  | Entities that are not analyzed will not be available for distribution.  
  
  2. If the object is a Uniface component, signature, startup shell, model entity (initial data), or a global object, click Compile. 

This usually resolves the error. 

  3. If necessary, update USYSANA to add, delete, and copy compiled DTDs, signature descriptors, and entity descriptors. 

  4. If the object is a local file and it cannot be found in the file system using the given path, check your assignment file for incorrect redirection of files. 

![Note icon](../images/note_icon.gif)Note: The browser searches directly on the local file system, whereas the archive list is retrieved and displayed using locations specified in the assignment file.

**Related Information**  

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")

Define and Create UAR Files in the Development Environment

Update Descriptors (ULANA and USYSANA)