[📋 Table of Contents](../toc.md)

---

# SYSENV

The entities of the application model SYSENV contain the permissions, preferences, and shortcuts for use by the Uniface Development Environment that have been established at your site. The Development Environment locates the tables or files associated with these entities on the path $SYS. 

The Uniface online help contains complete information on permissions and preferences, which are defined briefly here: 

  * Permissions are established by user groups; each user group contains one or more individual users. The permissions for a user group define the areas of functionality of the Development Environment that members of that group may access. 

  * Preferences are established for individual users. Every individual user is governed by the systemwide preferences that have been set by the project manager. Individuals with suitable permissions may establish their own preferences. 

  * Shortcuts are established for individual users. Every individual can establish shortcuts to various parts of the Development Environment that allow easy access from the workspace to the selected areas. 

The entities of the application model SYSENV are summarized in the table and described below. Relationships between the entities are illustrated in the figure: 

Table 1. Entities of the SYSENV Application Model Entity  |  Can create overflow table or file?  |  Description   
---|---|---  
_Subjects of permissions and preferences:_  
UMEMBER  |  N  |  Member of a user group.   
USUBJ  |  Y  |  Subject of a permission or preference (user or user group).   
_Permissions:_  
UPERMIT  |  N  |  Permissions per user group.   
_Preferences:_  
USYSPRF  |  N  |  System preferences.   
UUSRPRF  |  N  |  User preferences.   
_Shortcuts:_  
USCUT  |  N  |  Shortcuts per user.   
  
## UMEMBER.SYSENV

UMEMBER describes each member of a user group. Each occurrence is identified by the name of the user group and the name of the individual user. (In other words, UMEMBER is used to implement the many-to-many relationship of USUBJ, which contains user groups and individual users, with itself.) 

## UPERMIT.SYSENV

UPERMIT contains information on the permissions established for each subject of permissions (either an individual user or a user group). Each occurrence is identified by the name and type of the subject and by the type of the permission. 

## USCUT.SYSENV

USCUT contains information on the shortcuts the user has defined on the various workspaces of the Development Environment. Each shortcut is identified by the users logon name and a workspace code. 

## USUBJ.SYSENV

USUBJ contains information on the subjects of permissions and preferences. Each subject can be either an individual user or a user group. Each occurrence is identified by: 

  * Indication of whether the subject is an individual or a group. 

  * Name of the subject, that is, either an individual users logon name or the name of the user group. 

Each occurrence of USUBJ can contain such information as: 

  * Actual name of the individual user. 

  * Users password. 

## USYSPRF.SYSENV

USYSPRF contains information on the systemwide preferences that have been established by the project manager. Each occurrence is identified by the name of the preference and the user logon name of the project manager. 

## UUSRPRF.SYSENV

UUSRPRF contains information on the preferences established for each subject of preferences (either an individual user or a user group). Each occurrence is identified by the name of the subject and the name of the preference.