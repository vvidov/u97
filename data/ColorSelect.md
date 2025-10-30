[📋 Table of Contents](../toc.md)

---

# Active Background Color

The Active Background Color (BackColorSelect) property defines the background color of a tab, menu item, or panel button when it has been selected. 

Attribute |  Description  
---|---  
Physical Property Name|  BackColorSelect  
Property Name|  Command Button: Active Background Color  
TabEx: Active Tab Background Color  
Other widgets and controls: Use physical name in More Properties dialog, or define in usys.ini  
Property Type|  string  
Dynamic?|  Yes for widgets  
No for menus and panels  
Default Value|  None  
Valid Value|  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see Standard Colors.   
  
## Applies To

  * Command Button
  * [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")
  * Drop-Down List
  * List Box
  * TabEx
  * Menu Objects
  * Panels

## TabEx

For tabs, the Active Tab Background Color is only applicable if the Tab Colors property has a color value. If you have defined a single color for the tabs, you can define a color to show the active tab. However, if all the tab have different colors, the active tab color is more difficult to distinguish.

## Menus and Panels

For menus and panels, the BackColorSelect property can only be set in the .ini file. For example:

     ;usys.ini
    [application]
    menu=umenu(backcolor=blue;backcolorselect=yellow)
    panel=upanel(backcolor=blue;backcolorselect=green)

## Example: Setting the Active Color in Proc

The following code example builds a list of tab color properties (vProperties) and assigns them to the TAB field:

     vProperties = "" ; string variable
    putitem/id vProperties,"tabcolors","lightgoldenrod1"
    putitem/id vProperties,"backcolorselect","gold"
    $fieldproperties(TAB) = vProperties

Figure 1. Active Tab Color  
![Colored tabs with the active tab a different color](../images/tabstrip_colorselect.png)

**Related Information**  

Tab Colors