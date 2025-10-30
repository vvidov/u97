[📋 Table of Contents](../toc.md)

---

# Color List

The color list widget displays a list of system or Web colors for selection.

Characteristic |  Description  
---|---  
Logical Widget Name: |  ColorList  
Physical Widget Default Definition:  |  ucolorlist (font=label)  
Standard Triggers: |  Detail (Field), Value Changed  
Extended Triggers: |  None  
Supported in Grid?: |  Yes  
  
## Description

The color list widget shows a predefined set of colors, including the name and color representation. The value of the field represented by this widget is the name of the color as is shown in the list. The color list provides a wrapper around the standard Microsoft Windows list box, enabling it to be used in Uniface.

The displayed color set is determined by the Color Type property. For example:

System Color List |  Web Color List  
---|---  
![Graphical content.](../images/colorlist_system.png) |  ![Graphical content.](../images/colorlist_web.png)  
  
The color list widget supports the system and Web colors. Proc statements such as fieldvideo and curocvideo can be used.

Table 1. Color List Properties Property  |  Physical name  |  Dynamic?   
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  No   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes   
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.") |  BackColorFill |  Yes  
Active Background Color |  BackColorSelect |  Yes  
Bottom Line |  BottomLine |  Yes   
Color Type |  ColorType |  Yes   
Foreground Color |  ForeColor |  Yes   
Active Foreground Color |  ForeColorSelect |  Yes  
Frame |  Frame |  No   
Label Font |  LabelFont |  No   
Widget Font |  Font |  Yes   
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  PopupRect |  Yes   

**Related Information**  

[Color Handling](colorHandling.md "The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value \(expressed as decimal or hexidecimal values\).")

Standard Colors

List Box