[📋 Table of Contents](../toc.md)

---

# Application Resources

Uniface application resources are the runtime components and libraries, HTML files, images, and other files that make up an application. 

Runtime objects include compiled components, startup shells, global objects, signatures and definitions that can be interpreted by the Uniface runtime process. They are generated from development objects during compilation. 

By default, the Development Environment writes all compiled objects to the file system in a standardized directory structure. This same location is used by Uniface to read resources when testing and debugging application components during development.

During deployment, the runtime objects are packaged into Uniface archive (UAR) files, which can be examined and manipulated with any standard file compression utility.

In a deployed application, Uniface reads the UAR files listed in the [RESOURCES] section of the application assignment file. 

![Note icon](../images/note_icon.gif)Note: In classic deployment mode, some resources are packaged as DOL and URR files. It is also possible for compiled objects to be written to other locations. 

**Subtopics**

  * Standardized Directory Structure  
Runtime objects are always stored in a fixed directory structure, both when generated during compilation and when packaged in a UAR file for deployment. 
  * [UAR Files](deploymentArchives.md)  
A Uniface Deployment Archive (UAR) file is compressed file containing application resources, such as compiled components, global objects, descriptors, and other application files.
  * [Resources Deployment Path ($RES)](RESpath.md)  
The resources deployment path ($RES) is a logical path on which deployed runtime objects are found. By default, $RES points to the UAR files listed under the [RESOURCES] section of the assignment file. 

**Related Information**  

[Classic Deployment](classicDeployment.md "The classic deployment approach stores runtime objects in a variety of formats and locations. It is less compact and more complicated to use than the standardized approach.")

[DOL Files](Dynamic_Object_Libraries.md "A Dynamic Object Library \(DOL\) contains compiled global objects needed by Uniface at run time. DOL files are used only for classic deployment, and can be generated using the /dol command switch.")

URR Files