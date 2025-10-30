[📋 Table of Contents](../toc.md)

---

# Active Image

The ImgSelect (Active Image) property specifies the image to use when the button, tab, or menu item is selected. 

Attribute |  Value  
---|---  
Physical Property Name|  ImgSelect  
Property Type|  String  
Dynamic?|  Yes, except for menus.   
Default|  None  
Valid Value|  @ImageFile or ^GlyphName  
  
## Description

For the widgets, this property only works when a Default Image is set. 

For command buttons, this property is supported only when the Representation property is set to Uniface.

For menus, this property can only be set in the application initialization file and applies to all menus. If ImgSelect, it overrides the BackColorSelect property. 

## Example: Setting ImgSelect for Menus

In usys.ini:

     [application]
    menu=umenu(ForeColor=black;ImgSelect=yellow.png)

## Applies To

  * Command Button

  * TabEx

  * Menu Objects

**Related Information**  

Default Image