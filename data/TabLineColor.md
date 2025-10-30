[📋 Table of Contents](../toc.md)

---

# Tab Line Color

The TabLineColor (Tab Line Color) widget property defines the color of the line displayed under tabs in the tab strip. It is ignored if the widget has a frame.

Attribute |  Value  
---|---  
Physical Property Name|  TabLineColor  
Property Label|  Tab Line Color  
Property Type|  String  
Dynamic?|  Yes  
Default|  N/A  
Valid Value|  A web color name, system color name, or an RGB hexadecimal number (prefixed by a hash mark). (Decimal RGB colors are not supported.) For more information, see [Standard Colors](systemAndWebColors.md "Uniface supports standard color definitions including system colors as defined by the operating system, Web colors defined by the W3C, and RGB \(red-green-blue\) colors expressed in hex or decimal numbers. Any of these color definitions can be used when defining the value of foreground and background colors of components, widgets, panels, and toolbars.").  
  
## Description

In addition to setting the tab line color, you can specify the width of the tab line using TabLineColor.

The TabLineColor and related tabling properties are overridden if Frame is true.

## Example: Tab Line Color and Width

The following Proc code sets the TabLineColor to red and the TabLineWidth to 4 pixels:

     vProperties = "" ; string variable to contain widget properties
    
    ; Create list of properties
    putitem/id vProperties,"tablinecolor","red"
    putitem/id vProperties,"TabLineWidth","4"
    
    ;Assign propoperties list to field TAB
    $fieldproperties(TAB) = vProperties

Figure 1. 4-Pixel, Red Tab Line  
![4-Pixel, Red Tab Line](../images/tablinecolor_width.png)

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")

**Related Information**  

[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.")