[📋 Table of Contents](../toc.md)

---

# $ude exist

Check whether a runtime object, symbol table, or Proc listing exists.

$ude("exist", "Type;ObjectType", ObjectName, "" {, OptionList} ) 

## Arguments

  * Typetype of information; one of resources_output, symbolTable, or listing

  * ObjectTypetype of development or runtime object. See Object Types. 

  * ObjectNamestring specifying an object name

  * OptionListassociative list containing one or more options that are appropriate to the operation or the ObjectType. See Option List. 

## Return Values

Table 1. Values Returned by $ude ("exist") Value |  Description  
---|---  
1 |  Specified object exists.   
0 |  Specified object does not exist.   
  
If $status returns <0, an error occurred. $procerror contains the exact error and $procerrorcontext provides the details. 

## Description

Use $ude ("exist") to check whether an object, symbol table, or Proc listing exists. 

## Object Types

Use GOLD separators in specifying specific types of runtime objects. Depending on the object type, you may need to specify additional options. 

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
  
## Example: Check the Existence of Global Objects

When checking for global objects, you must specify the library, as well as the language for menus, messages, glyphs, and drag-and-drop formats. For example:

     $Returnal$=$ude("exist","symboltable;panel", "menu1","","library=MyLib")
    $Return$=$ude("exist","listing;proc", "menu1","","library=MyLib")
    $Return$=$ude("exist","resources_output;menu", "menu1","","library=MyLib;language=usa")

Table 4. History Version |  Change  
---|---  
9.3.01 |  Introduced  

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

Lists and Sublists

Resources Output Path ($RSO)