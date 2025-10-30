[📋 Table of Contents](../toc.md)

---

# Standardized Deployment

In the standardized approach to application deployment, applications are packaged and deployed as Uniface archive files (UARs), each containing the components, descriptors, menus and other objects that need to be distributed together. 

UAR files make it easy to deploy and upgrade applications because you can control which resources are included in a UAR file. For example, you can package all remotely executed services in one UAR that is then deployed to the central server where they are executed. You can package client components such as forms in a separate UAR that is deployed to each client machine. Alternatively, you can create a single UAR representing a complete application module, or a set of UARs that each contain objects of the same type, such as glyphs or descriptors.

When updates are required, you can release the updated files in their own UAR, which overlays the resources in the previously deployed UAR. 

Because the UAR files compress the application resources, they provide a smaller footprint than the classic deployment approach. 

To support standardized deployment: 

  * Each Uniface application object (components, global objects, libraries, and descriptors) is stored as an individual resource file in a standardized directory structure. This ensures that Uniface can quickly find and load required resources, whether they are located in a UAR or on the file system (which is the default during development and testing). For more information, see Standardized Directory Structure.

  * Assignment settings control the location and search order that Uniface uses when loading and running application resources: 

    * The $SEARCH_RESOURCES assignment setting is used to enable standardized deployment. It must be set to resources_only or resources_first. For more information, see [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.").

    * The [RESOURCES] section lists the UAR files or directory locations containing application resources. For more information, see [[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.").

    * The [FILES] section can be used to specify the locations of non-Uniface objects, such as HTML files. For more information, see [[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.").

    * A $RES path can direct Uniface to look in the [RESOURCES] section for the locations of files listed in the [FILES] section. 

**Subtopics**

  * [Deploy Using the Standardized Approach](deploymentProcessOverview.md)  

  * [Define and Create UAR Files in the Development Environment](Define_the_Deployment_Archive_file.md)  
Before deploying a Uniface application, you need to create a Uniface Archive (UAR) file containing the runtime files. 
  * Update a Deployed Application  
You can deploy a new version of an application, or just a updated set of objects, without shutting down the Uniface Router and application servers.