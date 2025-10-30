[📋 Table of Contents](../toc.md)

---

# $ude import symboltable

Import symbol table files into the UXCROSS repository table

$ude ("import", "symboltable{ ;ObjectType}",  ObjectProfile, "" {,OptionsList} )

$ude ("import", "symboltable ",  ObjectProfile, "" {,OptionsList} )

## Arguments

  * ObjectTypetype of development or runtime object. See Object Types. 

  * ObjectProfilestring specifying an object name; if no ObjectType is specified, it can contain wildcards. 

  * OptionsListassociative list containing one or more options that are appropriate to the operation or the ObjectType. See Options List. 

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
Context=Context |  Context of the information. For $ude("import"), the value is UDE Import.   
InputRecords=Number |  Records to be imported.  
OutputRecords=Number |  Records imported.   
  
## Description

When used with the symboltable keyword, $ude ("import") imports data from symbol table files in the project directory to the UXCROSS.DICT repository table.

## Object Types

Use GOLD separators in specifying specific types of objects. Depending on the object type, you can also specify additional options. 

Table 3. Supported Object TypesObject Type | Keyword  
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
  
## Options List

Use GOLD ; in specifying multiple options.

Table 4. Import Options Option |  Description  
---|---  
commitinterval=Number |  Frequency with which data is stored in the database, expressed as the number of occurrences  
library=LibraryName |  Specify the library if ObjectType is a global object.  
language=Language |  Specifies the language if ObjectType is library;{message | glyph | format | menu}   

     $status$ = $ude("Import", "Symboltable;Menu", "UM_STARTBAR", "", "Library=UM_LIB;Language=USA")

Table 5. History Version |  Change  
---|---  
9.3.01 |  Introduced  

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

Symbol Tables