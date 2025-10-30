[📋 Table of Contents](../toc.md)

---

# $ude load

Load a symbol table or Proc listing from a file into a field or variable.

$ude ("load", "Type;ObjectType" , ObjectName {, OptionList} )

## Parameters

  * Typetype of information; either symbolTable or listing

  * ObjectTypetype of development or runtime object. See Object Types. 

  * ObjectNamestring specifying an object name 

  * OptionListassociative list containing one or more options that are appropriate to the ObjectType. See Option List. 

## Return Values

$ude ("load") returns an associative list or references, or an empty string, if no references are available. 

## Description

$ude ("load") loads the contents of a symbol table or Proc listing file into a field or variable. 

The returned value can be long. When loading the data into a field, ensure that the field syntax is set to large enough to handle the data. 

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
  
If Type is listing, it is not possible to specify panel.

## Option List

If the ObjectType is a global object, you must also specify the language and library. Use GOLD ; when specifying multiple options.

Table 2. Options Option |  Description  
---|---  
library=LibraryName |  Mandatory if ObjectType is a global object.  
language=Language |  Mandatory if ObjectType is message | glyph | format | menu  
  
## Example: Loading a Proc Listing

     $status$ = $ude("Exist", "Listing;Component", $NAME$,"","")
    if ($status$ = 0) 
       putmess "A listing for %%$NAME$%% does not exist"
    elseif ($status$ = 1)
       vListing = $ude("Load", "Listing;Component", $NAME$, "", "")
       lfiledump/append vListing, "listing.txt" 
    endif

Table 3. History Version |  Change  
---|---  
9.3.01 |  Introduced  

**Related Information**  

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")

Symbol Tables