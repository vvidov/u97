[📋 Table of Contents](../toc.md)

---

# $ude delete

Delete a symbol table or Proc listing, or a runtime object on the $RSO path.

$ude("delete", "Type;ObjectType", ObjectName, "" {, OptionList} ) 

## Arguments

  * Typetype of information; one of resources_output, symbolTable, or listing

  * ObjectTypecompiled object type; if it is a global object, the library and language must be specified in the Options. For the object syntax, see Object Types. 

  * ObjectNamestring specifying an object name or retrieve profile for one or more objects of type ObjectType

  * OptionListassociative list containing one or more options that are appropriate to the ObjectType. See Option List. 

## Return Values

Table 1. Values Returned by $ude ("delete") Value |  Description  
---|---  
1 |  Success.   
0 |  Specified object does not exist.   
<0 |  An error occurred. [$procerror](procerror.md "Return the reason for an error in Proc execution.") contains the exact error and [$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.") provides the details.   
  
## Description

Use $ude ("delete") to delete a runtime object, symbol table, or Proc listing. 

## Object Types

Depending on the object type, you can also specify additional options. 

Table 2. Supported Object Types Object Type |  Syntax |  Applies To  
---|---|---  
symboltable |  listing |  resources_output  
Startup shells |  application |  X |  X |  X  
Signatures |  signature |  |  |  X  
Components |  component |  X |  X |  \--  
|  form |  X |  X |  X  
|  server_page |  X |  X |  X  
|  report |  X |  X |  X  
|  service |  X |  X |  X  
|  entity_service |  X |  X |  X  
|  session_service |  X |  X |  X  
Global variables |  variables |  |  |  X  
Global Proc |  proc |  X |  X |  X  
Menus, menu pars, and menu items |  menu |  X |  X |  X  
Panels |  panel |  X |  |  X  
Messages and help texts |  message |  |  |  X  
Glyphs |  glyph |  |  |  X  
Drag and drop formats |  format |  |  |  X  
Entity descriptor |  entity_descriptor |  |  |  X  
DTD |  dtd |  |  |  X  
Device translation table |  device_table |  |  |  X  
Ttranslation tables |  translation_table |  |  |  X  
  
## Option List

If the ObjectType is a global object, you must also specify the language and library (and class for a glyph). Use GOLD ; when specifying multiple options.

Table 3. OptionsOption | Description  
---|---  
library=LibraryName | Mandatory if ObjectType is a global object.  
language=Language | Mandatory if ObjectType is message | glyph | format | menu  
class=Class | Mandatory if ObjectType is glyph. Specifies the size and GUI platform.  
model=ApplicationModel | Specify the model if ObjectType is entity_descriptor.  
  
## Example: Deleting a Form from the $RSO Path

     $result$  = $ude("delete", "resources_output;component;form", "MY_FORM") 

Table 4. History Version |  Change  
---|---  
9.3.01 |  Introduced  

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

Lists and Sublists

Resources Output Path ($RSO)

Symbol Tables