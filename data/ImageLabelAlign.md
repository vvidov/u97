[📋 Table of Contents](../toc.md)

---

#  Label Image Alignment

The  Label Image Alignment property defines the position of the image relative to the label text, when the tab or button label specifies both an image and a text.. 

Attribute  |  Value   
---|---  
Physical Property Name  |  ImageLabelAlign  
Label Name |  Label Image Alignment  
Property Type  |  String   
Dynamic?  |  Yes   
Default  |  Left  
  
Table 1. Valid Values  Value  |  Meaning  |  Example  
---|---|---  
Left |  Image is placed to the left of the label |  ![ImageLabelAlign=left](../images/labelImageAlignLeft.png)  
Right |  Image is placed to the right of the label |  ![ImageLabelAlign=right](../images/labelImageAlignRight.png)  
Top |  Image is placed above the label |  ![ImageLabelAlign=top](../images/labelImageAlignTop.png)  
TopLeft |  Image is placed above the label, to the left |  ![ImageLabelAlign=topleft](../images/labelImageAlignTopLeft.png)  
TopRight |  Image is placed above the label, to the right |  ![ImageLabelAlign=topright](../images/labelImageAlignTopRight.png)  
Bottom |  Image is placed below the label |  ![ImageLabelAlign=bottom](../images/labelImageAlignBottom.png)  
BottomLeft |  Image is placed below the label, to the left |  ![ImageLabelAlign=bottomleft](../images/labelImageAlignBottomLeft.png)  
BottomRight |  Image is placed below the label, to the right |  ![ImageLabelAlign=bottomright](../images/labelImageAlignBottomRight.png)  
  
## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * TabEx

## Description

By default, when images are defined for tabs and command buttons, they are positioned to the left of the label. You can change the position using the ImageLabelAlign property. 

The following Proc code sets the image position right relative to the label.

     $fieldproperties(TABEX) = "imagelabelalign=right" 

## Command Button

For command buttons, this property is supported only when the Representation property is set to Uniface.

![Note icon](../images/note_icon.gif)Note: The size of the widget itself cannot be changed dynamically. If you change the ImgSize or ImageLabelAlign properties in Proc, ensure that the command button dimensions are large enough for the image and the text to fit.

## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * TabEx

**Related Information**  

Representation