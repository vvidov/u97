[📋 Table of Contents](../toc.md)

---

# Permissions System

Uniface provides a Permissions System that controls the functions that are available to developers in the Development Environment. You can make sure that only developers using a certain user identification can develop specific areas of an application. 

When you enable the Permissions System for the first time, the default permissions environment is created with the following users, groups, and permissions:

Table 1. Default Users, Groups, and Permissions User  |  Belongs to group  |  Permissions   
---|---|---  
SYSTEM  |  SYSTEM and WORLD  |  All   
USER  |  WORLD  |  Read-only   
  
When you create permissions, they are compiled to UOBJ. The sources for your permissions are stored in the tables associated with the entities of the SYSENV application model. In your assignment file, $SYS is the path to the DBMS containing the SYSENV application model and *.SYSENV is the path for the tables or entities contained in the SYSENV application model. 

**Subtopics**

  * [Defining Access Permissions for the Development Environment](DEFINING_A_GROUP_IN_THE_PERMISSIONS_SYSTEM.md)  
Use the Permissions System to define groups, users, and their access permissions. Permissions are set for groups and each user is assigned to a group.