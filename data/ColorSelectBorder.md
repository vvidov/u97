[📋 Table of Contents](../toc.md)

---

# BorderColorSelect

Color of the border around a selected menu item or panel button. 

Attribute  |  Value   
---|---  
Physical Property Name  |  BorderColorSelect  
Property Type  |  String   
Dynamic?  |  No  
Default  |  Windows system default   
Valid Values  |  Web or system color name, or a hexadecimal number (prefixed by a hash mark). For more information, see Standard Colors.  
  
## Description

If no menu or panel properties are defined, the Windows theme manager determines whether a border is displayed around the selected menu item or button. 

If some properties are defined but BorderColorSelect is not, no border is set.

## Example: Setting ColorSelectBorder

The following properties, set in the usys.ini file, specify the colors to use for the background and border of the selected menu item:

     [application]
    menu=umenu(backcolorselect=#fdfdfd;BorderColorSelect=#3399ff)

## Applies To

  * Menu Objects
  * Panels