[📋 Table of Contents](../toc.md)

---

# $SEARCH_SKELETON

Specify the order of searching for layout definitions of server pages. 

$SEARCH_SKELETON {=} internal_only | internal_first | external_only | external_first

## Arguments

  * internal_onlysearches for the layout definition of a server page internally (default if there is an internal layout). 

  * internal_firstsearches for the layout definition of a server page internally. If the search fails, then it searches for the .hts file with the same name as the server page.

  * external_onlysearches for the .hts file with the same name as the server page (default if there is no internal layout).

  * external_firstsearches for the .hts file with the same name as the server page. If the search fails, then it searches for the layout definition of the server page internally.

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

A server page consists of a component definition and a layout definition. 

$SEARCH_SKELETON determines the order and locations in which Uniface searches for the layout definition of a server page to generate the XHTML file for the browser. 

This is useful if you use an external web layout editor to edit the layout of your server page. For example, you can use this setting if you migrated your web application from a Uniface version that used skeleton files to store the layout definition, and you want to keep it that way.

**Related Information**  

Static Server Pages