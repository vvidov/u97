[📋 Table of Contents](../toc.md)

---

# [RESOURCES]

Assignments in the [RESOURCES] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need. 

[RESOURCES]  
ResourceFile  
ResourceFileN

## Arguments

  * ResourceFilelocation of application resource files; usually a deployment archive. Wildcards (* and ?) are not supported.

## Description

The $SEARCH_RESOURCES determines whether the standardized or classic deployment approach is used. If it is set to resources_only, resources_first, or resources_last, a [RESOURCES] section must be present in the assignment file. For more information, see [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.").

Within the [RESOURCES] section, the search order is top-downthe first location (.uar file or directory) is searched first. If a directory is specified, it must conform to the standardized directory structure. It is also possible to specify a path, for example:

     ;myapp.asn
    [PATHS]
      $mya = tcp:servermachine+13001|user|password|ust
    
    [RESOURCES]			
      c:\MyCompany\myapp._updates_20080102.uar
      $mya:myapp.uar

The $RES path setting can be used to redirect other (non-standard resource) files. For example:

     [FILES]
    myfile.txt = $RES:TXT/*.txt

This assignment resolves the path of myfile.txt via the [RESOURCES] paths.

## Updating a Deployed Application

For applications that have been deployed using the standardized approach, you can deploy a new version of an application, or just a set of updated objects, without shutting down the Uniface Router and application servers. To do so, package the components in .uar files, and add the location of these files in the appropriate application or Uniface Server assignment files. For more information, see [Update a Deployed Application](UpdateADeployedApplication.md "You can deploy a new version of an application, or just a updated set of objects, without shutting down the Uniface Router and application servers.").

The following example shows extracts from the usys.asn file and application assignment file for application MyApp, including the location of an application update (myapp._updates_20080102.uar). 

     ;usys.asn
    [RESOURCES]
      usys:usys.uar
      usys:usys@nl.uar
      usys:usysicon.uar
    
    ;myapp.asn
    [PATHS]
      $mya = tcp:servermachine+13001|user|password|ust
    
    [RESOURCES]			
      c:\MyCompany\myapp._updates_20080102.uar
      $mya:myapp.uar
      c:\MyCompany\myapp@usa.uar
      c:\MyCompany\myapp@nl.uar
      c:\MyCompany\myapp@gly.uar
      c:\MyCompany\myapp@desc.uar

**Related Information**  

[Standardized Deployment](standardizedDeployment.md "In the standardized approach to application deployment, applications are packaged and deployed as Uniface archive files \(UARs\), each containing the components, descriptors, menus and other objects that need to be distributed together.")

[Standardized Directory Structure](StandardizedDirectoryStructure.md "Runtime objects are always stored in a fixed directory structure, both when generated during compilation and when packaged in a UAR file for deployment.")

[[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.")