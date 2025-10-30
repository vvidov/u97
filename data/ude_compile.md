[📋 Table of Contents](../toc.md)

---

# $ude compile

Compile development objects in the Repository. 

$ude("compile", ObjectType,ObjectProfile {,"",OptionList} )

## Arguments

  * ObjectTypelist of development object types. See Object Types. 

  * ObjectProfilestring specifying an object name or retrieve profile for one or more objects of type ObjectType

  * OptionListassociative list containing one or more options that are appropriate to the operation or the ObjectType. See Option List. 

Arguments can also be a field, variable, or function that evaluates to a string or list.

## Return Values

Table 1. Values returned by $ude and entitycopy Value |  Description  
---|---  
>=0 |  Success. Number of records where an attempt was made to process them. Detailed information is returned in [$procReturnContext](procReturnContext.md "Get context information about the value returned by the Proc instruction that last set $procReturnContext.").  
<0 |  An error occurred. [$procerror](procerror.md "Return the reason for an error in Proc execution.") contains the exact error and [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") provides the details.   
8066 |  8066- Copy failed: Open error on input file/table.  This error can occur when no entity descriptors cannot be found.  
  
Table 2. Items Returned by $procreturncontext . 

Items are omitted if their value is zero or an empty string.

Item |  Description  
---|---  
Context=Context |  Context of the information. For $ude("compile"), the value is UDE Compile.   
Error=Number |  Error number if process failed on error  
InputSignatures=Number |  Signatures found for compilation   
OutputSignatures=Number |  Signatures compiled   
InputComponents=Number |  Components found for compilation   
OutputComponents=Number |  Components compiled   
InputApplications=Number |  Applications found for compilation   
OutputApplications=Number |  Applications compiled   
InputModels=Number |  Models found for compilation   
OutputModels=Number |  Models compiled   
InputDescriptors=Number |  Entities found for compilation   
OutputDescriptors=Number |  Entities compiled   
InputLibraryItems =Number |  Library items found for compilation, such as menus, glyphs, global Proc   
OutputLibraryItems=Number |  Library items compiled   
Infos=Number |  Information messages generated during compilation   
Warnings=Number |  Warning messages generated during compilation   
Errors=Number |  Error messages generated during compilation  
Release=ReleaseNumber |  Number of the Uniface release of the source data.  
DETAILS=String |  Messages, warnings, and errors encountered during processing, structured as a list.   
  
## Object Types

When using $ude to compile objects, you must specify the development objects, providing the object type and profile. Use GOLD ; in specifying specific types of objects. Depending on the object type, you can also specify additional options. 

The following object types are supported by $ude("compile"):

  * signature

  * component

  * {component;}form

  * {component;}report

  * {component;}dsp

  * {component;}usp or {component;}server_page

  * {component;}service

  * {component;}entity_service

  * {component;}session_service

  * application

  * dtd

  * model

  * library

  * {library;}variables

  * {library;}proc

  * {library;}device_table

  * {library;}translation_table

  * {library;}panel

  * {library;}message

  * {library;}glyph

  * {library;}format

  * {library;}menu

For variables it is not possible to specify individual variables with the ObjectProfile The ObjectProfile is ignored, and all variables are compiled for the specified library (or for all libraries if no library was specified).

## Option List

The OptionList enables you to influence how the operation works. It is an associative list containing at least one option and value. Use GOLD ; in specifying multiple options. 

For example, the following command compiles all menus starting with F in the MyLib library:

     $result = $ude ("compile", "menu", "F*", "", "library=MyLib")

Table 3. Options Option |  Description  
---|---  
library=LibraryName |  Compiles the objects in the given library; supported only for global objects: ObjectType = variables | proc | menu | panel | message |format | glyph | translation_table | device_table  
language=Language |  Compiles language-independent objects (variables, Proc, tables, and panels), plus the language-dependent objects (menus, messages, glyphs, and formats) that match the specified language. Supported only for global objects: ObjectType = menu | message | glyph | format  
  
If ObjectType does not specify a global object, the library and language options are ignored.

Table 4. Supported Profile and Options for Global Objects ObjectType |  ObjectProfile |  OptionList  
---|---|---  
language |  library  
library |  Y |  Y |  Y  
variables |  |  |  Y  
proc |  Y |  |  Y  
device_table |  Y |  |  Y  
translation_table |  Y |  |  Y  
panel |  Y |  |  Y  
menu |  Y |  Y |  Y  
message |  Y |  Y |  Y  
glyph |  Y |  Y |  Y  
format |  Y |  Y |  Y  
  
Specifying the ObjectType as library is the same as specifying all global objects. You can use the library and language options to restrict compilation to a specific library or to a specific language. 

## Example: Compiling Entities

The following instruction analyzes (compiles) a single entity and generates and entity descriptor file (.edc).

     $result = $ude ("compile" ,"model" , "Entity.Model" ,"")

The following instruction compiles all entities in MYMODEL:

     $result = $ude ("compile" ,"model" , "*.MYMODEL" ,"")

## Example: Compiling Components

The following instruction compiles all components beginning with my:

     $result = $ude("compile", "component", "my*")

For example, this returns 0 in $result and the following in $procreturncontext:

     Context=UDE Compile;
    InputComponents=4;
    OutputComponents=4;
    Infos=5;
    Warnings=19;
    Details=
     ID=1016!!;
      MESSAGE=(Fields for) entity ENTITYEX not found in application model, generating now...!!;
      SEVERITY=Warning!;
     ID=1043!!;
      MESSAGE=Field CAL assumed maximum length of 40.!!;
      SEVERITY=Warning!;
     ID=1043!!;
      MESSAGE=Field SELDATE assumed maximum length of 40.!!;
      SEVERITY=Warning!;
     ID=1016!!;
      MESSAGE=(Fields for) entity BTNS not found in application model, generating now...!!; 
      SEVERITY=Warning!;
    
    ...

## Example: Compiling Libraries and Global Objects

Compile all global objects in all libraries:

     $result = $ude ("compile", "library")

Compile all global objects in the MyLib library:

     $result = $ude ("compile", "library", "", "*", "library=MyLib")

Compile all menus in the MyLib library: 

     $result = $ude ("compile", "menu", "", "", "library=MyLib")

Compile all French-language messages and help texts in all libraries (language=FRA): 

     $result = $ude ("compile", "message", "", "", "language=FRA")

Compile all File menus, in all libraries:

     $result = $ude ("compile", "menu", "file")

## Example: Compiling DTDs

     $result = $ude("compile", "DTD", "myEntity", "", "model=myModel")

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

Lists and Sublists