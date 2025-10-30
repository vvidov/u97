[📋 Table of Contents](../toc.md)

---

# Default Image

The Default Image (ImgDefault) widget property specifies the image to use for the button or tab. 

Attribute |  Value  
---|---  
Physical Property Name|  ImgDefault  
Property Type|  String  
Dynamic?|  Yes  
Default|  None  
Valid Value|  @ImageFile or ^Glyph  
  
## Description

Use this property if you want to represent a button or tab with an image. The size of the image affects the size of widget. Uniface looks for images in the directory specified by the Images setting in the [paths] section of usys.ini.

For command buttons, this property only works if the Representation property is set to Uniface.

For the TabEx widget, specifying a value for this property overrides the Tab Colors property, and enables the Active Image, Hover Image, Tab Strip Image, Scroll Buttons properties to work (if defined). 

## Example: Specifying Images for Tabs

The following Proc code sets the images to display for a tab widget in its normal state, when a mouse cursor hovers over it, and when it is selected:

     vProperties = ""; string variable to contain widget properties
    
    ; Create a list of widget properties
    putitem/id vProperties,"imgdefault", "@gradient_default_blue.jpg"
    putitem/id vProperties,"imghover","@gradient_hover_white.bmp"
    putitem/id vProperties,"imgselect", "@gradient_select_green.bmp"
    
    ; Assign the properties list to the Tab widget
    $fieldproperties(TAB_FLD) = vProperties

Figure 1. Images for Tabs  
![Images used for tabs](../images/tabimages.png)

## Applies To

  * Tab

  * TabEx

**Related Widget Properties**  

[Active Image](AcitveImage_ImgSelect.md "The ImgSelect \(Active Image\) property specifies the image to use when the button, tab, or menu item is selected.")

Hover Image

Tab Strip Image

ScrollButtons

**Related Information**  

Specifying the Location of Image Files

[Images](IMAGES.md "Specifies the name of the directory where image files are stored. You can specify more than one directory by using a comma-separated list.")

Representation