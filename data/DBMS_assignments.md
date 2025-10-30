[📋 Table of Contents](../toc.md)

---

# DBMS Assignments

The data accessed by an application is located in the DBMS files or tables corresponding to application model entities. Each entity entity definition specifes a default DBMS to store data, and is assigned to one of the default paths that was created during installation, for example $SYB or $DEF. You can build the assignments defining the path that your application model entities follow to a particular connector. 

The installation process created assignments that direct each default path to an installation path, for example, $INS_SYB. Each installation path leads, in turn, to an associated connector. 

A typical working situation involves many types of users and situations, so you will often find that the default assignment in the entity definition is not sufficient. For example, it is possible that you need to use assignments in either a local or a global assignment file to direct entities to another connector or to give another name to an entity. 

The following types of assignments are typically used: 

  * Path-to-connector assignments 

  * Path-to-path assignments 

  * Entity-to-path assignments 

Although this is not a complete list, it is recommended you limit your choice to the ones mentioned. This makes it easier to maintain your path assignments and to avoid potential problems. 

The paths used in these assignments can be default paths, or they can be installation paths that were established during the installation process. They can also be your own user-defined paths. 

**Subtopics**

  * Path-to-Connector Assignments  
Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers. 
  * Path-to-Path Assignments  
Path-to-path assignments are used to direct one path to another path. This enables several paths to be directed to one path which opens a single channel to a DBMS. 
  * Entity-to-Path Assignments  
Entity-to-path assignments are used to provide and additional or alternative names or paths for entities.