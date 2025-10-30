[📋 Table of Contents](../toc.md)

---

# Standardized vs. Classic Deployment

Uniface provides two ways for deploying applications. By default, the standardized approach is used, but if required, the classic deployment approach is still available. 

  * Standardized deploymentall application resources are packaged into one or more Uniface Deployment Archive (UAR) files. These are copied to the required locations, and Uniface accesses them directly from the UARs. This is the default deployment mode and provides an easy and flexible way to install the application and update it. Uniface itself is deployed in this way. 

  * Classic deploymentapplication resources are packaged into a variety of files, depending on the type of application resourceDOL files for compiled global objects, URR files for descriptors, and component files on the file system. These are bundled into UAR files for distribution, but are extracted to the target locations using the Deployment Utility. Uniface reads the application resources from these locations.

Existing customers who wish to continue using the classic deployment approach, can still do so.

Table 1. Summary of Differences Between Standardized and Classic Deployment Characteristic |  Standardized |  Classic |  Comments  
---|---|---|---  
Location of runtime objects |  Everything in one or more .uar files |  Startup shells and components on file system Descriptors in .urr files Global objects in .dol files |  UAR, DOL, and URR files all use the zip compression format, and the internal directory structure is standardized. For example, all glyphs are store internally in \gly. See Standardized Directory Structure.  
Location of runtime objects for deployment ($RES path) |  Objects are located in a UAR listed in [[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.") |  DOLs, URRs, and locations specified in [[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.") |  You can use the /who command line switch to view this setting  
Location of runtime objects for development and testing ($RSO path)  |  Objects are compiled to the location specified by [$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") |  Objects are compiled to the Repository (UOBJ for global objects, ULANA for descriptors), and locations specified in [FILES] (startup shells and components) |  Strictly speaking, the location of compiled objects during development is not part of the deployment approach. However, the standardized approach makes it much easier to manage and package resources. Use /who to see how these paths are set.  
Assignment settings |  [RESOURCES] section required to specify the location of resources [FILES] section optional to specify the location of non-Uniface files. |  [FILES] section required to specify the location of both Uniface and non-Uniface files. |    
Search order |  [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.") specifies the order that Uniface searches to find resources. Does not include repository tables. |  $SEARCH_OBJECT and $SEARCH_DESCRIPTOR specify the locations Uniface searches. Can include Repository tables UOBJ, USYSANA, and ULANA. |    
Deployment tool |  [Resource Manager](ResourceManager.md "The Uniface Resource Manager \(URM\) is a command-line utility for manipulating Uniface application resources. It features zip file manipulation functions, conversion operations for updating UAR, DOL, URR, and DIS files, and support for the standardized archive directory structure and file redirection mechanisms.") |  Deployment Utility |    
Live deployment |  Under some conditions, UAR files can be deployed without stopping running servers |  Not possible |  See Update a Deployed Application.  

**Related Information**  

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")