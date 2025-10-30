[📋 Table of Contents](../toc.md)

---

# ForeColorDisabled

Color of the text when a menu item is disabled.

Attribute  |  Value   
---|---  
Physical Property Name  |  ForeColorDisabled  
Property Type  |  String  
Dynamic?  |  No  
Default  |  Windows system default   
Valid Values  |  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see Standard Colors.   
  
## Description

In some contexts, it may not be possible to select a menu item. For example, if no modifications have been made, the Save option could be disabled. To make this clear to the user, you can specify a different text color for the menu item using the ForeColorDisabled property.

## Example: Setting ForeColorDisabled

The following properties, set in the usys.ini file, specify the foreground colors to use for menu items:

     [application]
    menu=umenu(forecolor=black;forecolordisabled=grey;forecolorselect=green)

## Applies To

Menu Objects