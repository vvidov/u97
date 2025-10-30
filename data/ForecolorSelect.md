[📋 Table of Contents](../toc.md)

---

# Active Foreground Color

The Active Foreground Color (ForecolorSelect) property defines the color of the label text when the button, tab, or menu item is selected.

Attribute |  Value  
---|---  
Physical Property Name|  ForecolorSelect  
Property Type|  String  
Dynamic?|  Yes, except for menus.   
Default|  Value of Foreground Color  
Valid Value|  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see Standard Colors.   
  
## Description

For command buttons, this property only works if the Representation property is set to Uniface.

For menus, this property also determines the color of separators in menus. It can only be set in the application initialization file and applies to all menus. For example:

     menu=umenu(forecolor=black;ForeColorSelect=green)

## Applies To

  * [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.")
  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")
  * List Box
  * TabEx
  * Menu Objects

**Related Information**  

Representation