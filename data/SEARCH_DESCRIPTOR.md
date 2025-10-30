[📋 Table of Contents](../toc.md)

---

# $SEARCH_DESCRIPTOR

Specify the search order for descriptors for classic deployment. 

$SEARCH_DESCRIPTOR {=} FILE_ONLY | FILE_FIRST | DBMS_FIRST | DBMS_ONLY

## Arguments

  * FILE_ONLYsearch only the URR (default). 

  * FILE_FIRSTsearch the URR, then ULANA.DICT and USYSANA.TEXT. 

  * DBMS_FIRSTsearch ULANA.DICT and USYSANA.TEXT, then the URR (default in test mode). 

  * DBMS_ONLYsearch only ULANA.DICT and USYSANA.TEXT. 

## Defaults

Assignment file: |  application assignment files, usys.asn, idf.asn  
---|---  
Section: |  [SETTINGS]  
Default value: |  FILE_ONLY  
  
## Description

$SEARCH_DESCRIPTOR determines the order of the locations in which the Uniface application looks for entity and signature descriptors in a classically deployed application. 

![Note icon](../images/note_icon.gif)Note: This setting is applicable only for classic deployment. It is useful only if there is no [RESOURCES] section in the application assignment file, or if $SEARCH_RESOURCES is set to resources_excluded. 

Descriptors can be located in the following places: 

  * Tables or files associated with the entities ULANA.DICT and USYSANA.TEXT. (Testing for classic deployment)

  * URR file, either USYS:uana.urr or USYS:udesc.urr. (Classic deployment)

  * UAR file. (Standardized deployment)

## Defaults

In classic deployment, accessing information in a URR is faster than accessing information in a DBMS table such as ULANA.DICT, so if $SEARCH_DESCRIPTOR is omitted, it is assumed to be FILE_ONLY. At runtime, setting $SEARCH_DESCRIPTOR to another value can have a negative impact on performance. 

In test mode for classic deployment, the Development Environment always searches in ULANA.DICT and USYSANA.TEXT _before_ it searches in a URR, behaving as if $SEARCH_DESCRIPTOR is DBMS_FIRST. This behavior means that, when testing, the Development Environment always locates the most recently created entity or signature descriptor, ignoring any assignment that defines the search order. 

The search order for descriptors temporarily behaves as if $SEARCH_DESCRIPTOR is DBMS_FIRST when using the following switches and utilities:

  * /cpy

  * Convert Data

  * Create Table

  * SQL Editor

**Related Information**  

[Descriptors](Descriptors.md "Descriptors are formal descriptions of entities or components that Uniface uses to control the interface to them. They include entity descriptors and component signatures. Descriptors are generated and stored either to resource files or to the Repository table ULANA.DICT, depending on how the Development Environment is configured.")

URR Files

[Standardized vs. Classic Deployment](ResrouceBasedDeployment.md "Uniface provides two ways for deploying applications. By default, the standardized approach is used, but if required, the classic deployment approach is still available.")

[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.")

[$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.")