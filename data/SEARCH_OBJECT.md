[📋 Table of Contents](../toc.md)

---

# $SEARCH_OBJECT

Specify the order of searching for compiled objects in classic deployment. 

$SEARCH_OBJECT {=} FILE_ONLY | FILE_FIRST | DBMS_FIRST | DBMS_ONLY

## Arguments

  * FILE_ONLYsearch only the DOL (runtime default). 

  * FILE_FIRSTsearch the DOL, then UOBJ.TEXT. 

  * DBMS_FIRSTsearch UOBJ.TEXT, then the DOL. (testing default)

  * DBMS_ONLYsearch only UOBJ.TEXT. 

## Defaults

Assignment file: |  Any application assignment file  
---|---  
Section: |  [SETTINGS]  
Default value: |  FILE_ONLY  
  
## Description

$SEARCH_OBJECT determines the order and locations in which a classically-deployed Uniface application searches for compiled objects. 

![Note icon](../images/note_icon.gif)Note: This setting is applicable only for classic deployment. It is useful only if there is no [RESOURCES] section in the application assignment file, or if $SEARCH_RESOURCES is set to resources_excluded. 

Compiled objects can be located in the following places: 

  * Table or file associated with the entity UOBJ.TEXT. 

  * Dynamic Object Library (DOL) (either USYS:uobj.dol or USYS:usys.dol). 

  * UAR file. (Standardized deployment)

$SEARCH_OBJECT can be useful when testing classically deployed applications during development to ensure that an application gets the most recent version of a global object from the database instead of from the DOL file, or for comparing the behaviour of a new compiled object with the old. 

## Defaults

In classic deployment, accessing information in a DOL is faster than accessing information in a DBMS table such as UOBJ.TEXT, so if $SEARCH_OBJECT is omitted, it is assumed to be FILE_ONLY. At runtime, setting $SEARCH_OBJECT to another value can have a negative impact on performance. 

In test mode for classic deployment, the Uniface Development Environment always searches in UOBJ.TEXT first for objects which are loaded into components. However, objects that are loaded during application initialization (which takes place before test mode is set up), such as the initial keyboard translation table, device translation table, and language setup, are loaded from DOL. To search for all objects in UOBJ.TEXT first, $SEARCH_OBJECT must be set to DBMS_FIRST. 

## Compatiblity

  * $SEARCH_OBJECT replaces the obsolete setting $DBMS_OBJECTS. 

  * As of Uniface 9.3, names of compiled objects are not truncated to 16 characters before searching them. In previous versions, the name of a compiled object (for example global message) was always truncated to 16 characters. This can result in different behavior if you have code that relies on this behavior. 

**Related Information**  

[Standardized vs. Classic Deployment](ResrouceBasedDeployment.md "Uniface provides two ways for deploying applications. By default, the standardized approach is used, but if required, the classic deployment approach is still available.")

[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.")

[$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.")