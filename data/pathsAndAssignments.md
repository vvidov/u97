[📋 Table of Contents](../toc.md)

---

# Paths and Path Assignments

A path is a named route to a resource required by the application. A path can be to a DBMS connector, a network connector, a remote server, a GUI connector, or to another path. A path assignment is a setting that maps a path to the resource. Paths can be redirected to other paths, providing flexibility in configuration.

You can use the path mechanism to create as many routes to underlying databases as each DBMS can handle. The advantage of multiple routes is that system administrators can easily change from one DBMS to another, or redirect I/O from one database to another in the same DBMS, or apply varying degrees of operator privileges. The path mechanism is useful, for example, when going live with an application and changing database I/O from test data to production data. 

## Path Assignments

Path assignments typically define the route to a database. For example, the following path assignment goes to the SOLID DBMS connector and a physical database:

     $SOL SOL:nmpipe MyDatabase:|DBUsername|DBPassword

![Note icon](../images/note_icon.gif)Note: To prevent sensitive logon information from being visible in assignment files, you can use the Pathscrambler utility. For more information, see Encrypting Path Definitions..

There different types DBMS path assignments for different purposes:

  * Path-to-connector assignments to provide logon information for DBMS or network connectors. For more information, see Path-to-Connector Assignments.

  * Path-to-path assignments to direct application model entities on one path to another path. For more information, see Path-to-Path Assignments.

  * Entity-to-path assignments: 

    * To direct an entity or group of entities to another path 

    * To change the name of the target table for an entity or group of entities 

    * To specify the target directory when the path leads to a record- level DBMS 

For more information, see [Entity-to-Path Assignments](Entity_to_path_assignments.md "Entity-to-path assignments are used to provide and additional or alternative names or paths for entities.").

In addition, file-to-path assignments refer to server-based files and file-to-file assignments can assign or rename a file. 

In path assignments, USYS path logicals can be used to direct files to specific locations, without having to explicitly specify the complete path each time. For more information, see USYS Path Logicals.

##  Logical and Physical Paths 

There are physical paths and logical paths to databases. A physical path leads to a DBMS or network driver and can include a node name or a database name and logon information. For example: 

     $DBMS = sol:nmpipe userdata:|HarryJoe|hispw

A logical path is created by assigning one path to another path. For example: 

     $MyDB = $DBMS

Any name can be used for a logical path. 

**Subtopics**

  * Paths Available After Installation  
After you have installed Uniface, a number of paths are automatically available.
  * Two-Path Structure  
For each connector that you include in your Uniface installation, the installation procedure creates a two-path structure leading to that connector. The default path is directed to the installation path and the installation path is directed to the connector itself. 
  * [DBMS Assignments](DBMS_assignments.md)  
The data accessed by an application is located in the DBMS files or tables corresponding to application model entities. Each entity entity definition specifes a default DBMS to store data, and is assigned to one of the default paths that was created during installation, for example $SYB or $DEF. You can build the assignments defining the path that your application model entities follow to a particular connector. 
  * [File Assignments and Redirection](Non_DBMS_assignments.md)  
Non-DBMS files can include Uniface application resource files (such as UAR, DOL, URR, and XML files) that Uniface controls, as well as non-Uniface files (such as HTML files and text files) that may be used by the application. Uniface finds these files using locations listed in the [RESOURCES] assignment file section, and/or by file assignments in the [FILES] section. File assignments in the [FILES] section can be used to redirect non-DBMS files to other locations.
  * USYS Path Logicals  
USYS path logicals can be used in assignment files and Proc to direct files to specific locations, without having to explicitly specify the complete path each time.
  * [Assignments for Remote Services and Reports](Assignments_for_remote_services_and_reports.md)  
Assignments in the sections [SERVICES_EXEC] and [REPORTS_EXEC] direct the execution of each service or report component to a path specified in the [PATHS] section; the component is then executed by the Uniface server indicated by the path. 
  * User-Defined Paths  
You can use either path-to-path or path-to-connector assignments to define your own paths. For DBMSs with a limited number of logons, you can control the number of open channels by creating a user-defined path to a connector and directing other paths onto the new path. You can also choose to use user-defined paths to improve the readability of your assignment files. 

**Related Information**  

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")