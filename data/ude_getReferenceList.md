[📋 Table of Contents](../toc.md)

---

# $ude getReferenceList

Retrieve a list of all runtime objects referenced by a specified object. 

$ude ("getReferenceList" , "symboltable;ObjectType", ObjectProfile , "" {, OptionList} )

## Parameters

  * ObjectTypetype of development or runtime object. See Object Types. 

  * ObjectProfilestring specifying an object name of type ObjectType; wildcards are allowed. 

  * OptionListassociative list containing one or more options that are appropriate to the ObjectType. See Option List. 

## Return Values

The GetReferenceList operation returns a GOLD-separated list, or an empty string if the list is not available. The items in the list are returned using the general format: ObjectTypeCode/ObjectName. See Format of Listed Objects.

## Description

The $ude ("getReferenceList") creates a list of runtime objects that are referenced by the specified object. This list is created through an iterative process that extracts information from the specified symbol tables, as well as the symbol tables of referenced objects. The list therefore includes all the objects required by the specified object, including those that are indirectly used via other objects.

One of the most useful applications of this function is to create a list of runtime objects for inclusion in a deployment archive or distribution set.

## Object Types

Use GOLD separators in specifying specific types of objects. Depending on the object type, you can also specify additional options. 

Table 1. Supported Object TypesObject Type | Keyword  
---|---  
Startup shells | application  
Components | component  
Forms | form  
Server Pages | server_page  
Reports | report  
Services | service  
Entity Services | entity_service  
Session Services | session_service  
Application models | model  
Global Proc | proc  
Menus | menu  
Panels | panel  
  
## Option List

The OptionList enables you to specify additional object information. For example, you can provide additional details about the objects you want to load, such as the library and language of global objects. The OptionList is an associative list containing at least one option and value. Use GOLD ; in specifying multiple options.

Table 2. Options Option |  Description  
---|---  
library=LibraryName |  Specifies the library if ObjectType is menu or panel  
language=Language |  Specifies the language if ObjectType is menu  
class=Class |  Specifies the class (size and GUI platform) if ObjectType is glyph.   
  
## Format of Listed Objects

Object Type |  Syntax  
---|---  
Application shell  |  APS/ApplicationName  
Component |  CPT/ComponentName  
Entity  |  ENT/Entity@Model  
Include Proc  |  INC/Library  
Global Proc  |  PRC/Proc@Library  
Global Variables  |  VAR/$$REGISTER@Library  
Menu  |  MEN/Menu@Library@Language  
Panel  |  PNL/Panel@Library  
Messages  |  MSG/Message  
Formats  |  FMT/Format@Library@Language  
Device/Printer Tables  |  DVC/TableName  
Translation Tables  |  KTT/TableName  
Unicode (UTF-8)  |  UNI/FileName  
Files such as map files (usysmap.dsc), readme, and help files:   
Text Files  |  TXT/FileName  
Binary Files, Unknown Files |  FIL/FileName  
DTDs |  DTD/Entity@Model  
Numgen Counters  |  CNT/Counter@Library  

     $result=$ude("getReferenceList","symboltable;form", "UM1_START","","")

Produces the following output:

     CPT/UM1_START;
    MSG/1763;
    MSG/1634;
    MSG/1806;
    MSG/1500;
    <snip>
    
    INC/U;
    CPT/UM2_ORDER;
    CPT/UM5_ITEM;
    LIB/UM_LIB;
    PNL/UM5_PANEL;
    MEN/UM1_STARTBAR;
    ENT/NME@NM;
    VAR/$$REGISTER@UM_LIB;
    ENT/ORDERLINE@UORDERS;
    MSG/2202;
    <snip>
    
    MEN/UM2_ORDERBAR;
    ENT/ORDER@UORDERS;
    ENT/ITEM@UORDERS;
    MEN/UM1_STARTBAR@UM_LIB@USA;
    MEN/OK;
    MEN/UM1_STARTMENU;
    MEN/UM2_ORDERBAR@UM_LIB@USA; 
    MEN/UM2_ORDERSMENU;
    MEN/UM2_ITEMSMENU;
    MEN/CANCEL;
    MEN/OK@UM_LIB@USA;
    MEN/UM1_STARTMENU@UM_LIB@USA;
    MEN/UM2_ORDERSMENU@UM_LIB@USA;
    MEN/UM2_ITEMSMENU@UM_LIB@USA;
    CPT/UM3_SELITEM;
    MEN/CANCEL@UM_LIB@USA;
    MEN/UM3_SELITEMBAR;
    MEN/UM3_SELITEMBAR@UM_LIB@USA;
    MEN/U3_SELITEMMENU;
    MEN/U3_SELITEMMENU@UM_LIB@USA

Table 3. History Version |  Change  
---|---  
9.3.01 |  Introduced  

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

Symbol Tables