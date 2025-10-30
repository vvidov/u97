[📋 Table of Contents](../toc.md)

---

# $ude export

Export data from the Repository. 

$ude("export",ObjectType,ObjectProfile,{ZipArchive:}Filename {,OptionList} ) 

## Arguments

  * ObjectTypelist of development object types. For more information, see Object Types.. 

  * ObjectProfilestring specifying an object name or retrieve profile for one or more objects of type ObjectType

  * ZipArchiveoptional name of a zip archive to contain one or more XML files, for example ziparchive.zip (the full string would be ziparchive.zip:myxmlfile.xml)

When a ZipArchive is specified, it is created in the Zip64 format.

  * Filenamestring specifying the name of a Uniface XML file, for example myxmlfile.xml

  * OptionListassociative list containing one or more options that are appropriate to the ObjectType. For more information, see Option List..

Arguments can also be a field, variable, or function that evaluates to a string or list.

## Return Values

$ude returns the number of records where an attempt was made to process them. This may differ from what is expected. 

Table 1. Values returned by $ude and entitycopy Value |  Description  
---|---  
>=0 |  Success. Number of records where an attempt was made to process them. Detailed information is returned in [$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.").  
<0 |  An error occurred. [$procerror](procerror.md "Return the reason for an error in Proc execution.") contains the exact error and [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") provides the details.   
8066 |  8066- Copy failed: Open error on input file/table.  This error can occur when no entity descriptors cannot be found.  
  
Errors from -1 through -15 do not stop $ude processing, with the exception of error -9 <UIOSERR_LOGON_ERROR>. The number of ignored errors is returned in $procreturncontext, along with additional information, such as the Uniface release number of the source data, the number of input and output records processed, and messages, warnings, and errors encountered during processing.

## Results

Table 2. Items Returned by $procreturncontext . 

Items are omitted if their value is 0 or an empty string.

Item |  Description  
---|---  
Context=Context |  Context of the information. For $ude("export"), the value is UDE Emport.   
InputRecords=Number |  Records to be exported.  
OutputRecords=Number |  Records actually exported.   
WriteErrorsContinues=Number |  Write errors encountered that did not stop the export action.  
InputDescriptors=Number |  Descriptors to be exported. The same descriptor can occur more than once.  
OutputDescriptors=Number |  Signatures actually exported. This can be less than the number of InputDescriptors if void mappings are encountered. Specifies the subsytem if ObjectType is signature   
DETAILS=String |  Messages, warnings, and errors encountered during processing, structured as a list.   
  
## Use

$ude requires a fully configured Development Environment and Repository to be available.

Allowed in form, report, and server page components (and in service components that are not self-contained) 

## Description

The $ude "export" function enables you to create components that support your own development processes, for example, in automating exports and backups. It is not intended for use in applications in the runtime environment, for example to export application data. For this purpose, you can use entitycopy.

By default, exported items are sorted in order of primary key.

## Object Types

When using $ude to export or compile objects, you must specify the development objects, providing the object type and profile. Use GOLD ; in specifying specific types of objects. Depending on the object type, you can also specify additional options. 

The following object types are supported by $ude ("export")

  * signature

  * component

  * component;application

  * application

  * model

  * library

  * library;constants

  * library;variables

  * library;proc

  * library;include

  * library;device_table 

  * library;translation_table 

  * library;panel

  * library;message

  * library;glyph

  * library;format

  * library;menu

  * Templates:

    * entity;interface 

    * field;interface 

    * field;syntax 

    * field;layout 

    * field;template 

## Option List

The OptionList enables you to influence how the operation works based on the object. For example, you can provide additional details about the objects you want to export, such as the library and language of global objects. The OptionList is an associative list containing at least one option and value. Use GOLD ; in specifying multiple options.

Table 3. Options Option |  Description  
---|---  
append=True | False |  Append the objects or data to an existing XML file. The XML file may be located within a zip archive.  
keepopen=True | False |  Keep an XML file open in preparation for appending more data. By default, export flushes and closes the file each time. However, to improve performance in cases when appending to a file, use this option to keep the file open.  If you set this option to True, you must explicitly flush and close the file using flush or lflush.  
printinterval=Number |  Frequency with which a message is displayed, expressed as a number of occurrences  
commitinterval=Number |  Frequency with which data is stored in the database, expressed as the number of occurrences  
CompIsLeading=True | False |  Export sequence is based on components, not subsustems, if ObjectType is signature  
inclCompDef=True | False |  Specify whether to include component definitions when exporting, if ObjectType is signature  
subsystem=SubsystemName |  Restrict the signatures to be exported to the specified subsystem, if ObjectType is signature. Profile characters can be used, for example, !XYZ  exports all except signatures in the XYZ subsystem.  
usedefsubsys=True | False |  If True, signatures are exported from the default subsystem. If False, signatures are exported from the subsystems specified by option subsystem.  ![Note icon](../images/note_icon.gif)Note: Use either usedefsubsys=True or subsystem=SubsystemName, but not both.  
library=LibraryName |  Specifies the library to export, if ObjectType is library;{variables | proc | include | device_table | translation_table | panel}  
language=Language |  Specifies the language if ObjectType is library;{message | glyph | format | menu}   
class= |  Specifies the class (size and GUI platform) if ObjectType is glyph.   
  
## Example: Exporting Data

The following instruction exports all components whose names start with my to the mycomponents.xml XML file in the myzip.zip archive:

     vResult = $ude("export", "component", "my*", "xml:myzip.zip:mycomponents.xml")

The following instruction exports all include Proc in the mylib library to the includes.xml file in the myzip.zip archive:

     vResult = $ude("export", "library;include", "*", "xml:myzip.zip:includes.xml", "library=mylib")

## Example: Exporting All Library Objects

To export a library and all its objects, you need to specify each type of object:

     ; *** export an entire library ***
    $1 = $ude("export", "library", "MUSIC", "musiclib.xml")
    $1 = $ude("export", "library;constants", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;variables", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;proc", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;include", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;device_table", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;translation_table", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;panel", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;message", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;glyph", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;format", "*", "musiclib.xml", "append=true;library=MUSIC")
    $1 = $ude("export", "library;menu", "*", "musiclib.xml", "append=true;library=MUSIC")

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

$ude import

Syntax of File and Directory Names

Lists and Sublists

Zip Files