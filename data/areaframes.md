[📋 Table of Contents](../toc.md)

---

#  [areaframes]

The [areaframes] section is used to set properties for area frames in Form and Report components. 

Each entry in this section has the following syntax:

FrameName{.ComponentName}=uframe(Properties)

Example:

     [areaframes]
    framestyle1=uframe(bordertype=flat;forecolor=red;borderradius=20px)

  * FrameNamename of the frame, as defined in the Development Environment.

  * ComponentNamename of a component in which the named frame is defined.

  * Propertiessemi-colon separated string of property-value pairs. The maximum length is 1024 characters.

Table 1. Area Frame Properties  Physical Property Name  |  Property   
---|---  
Attach |  [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")  
BorderType |  [BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.")  
BorderRadius |  [BorderRadius](BorderRadius.md "The BorderRadius property causes the border of the area frame or entity to have rounded corners. The degree of rounding is determined by the value of the property.")  
**Color Properties** |    
BackColor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
ForeColor |  [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).")  
BorderColor |  [BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.")  
BackColorFill |  [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
BackcolorStart |  [BackColorStart](BackColorStart.md "The BackColorStart widget property determines the color to use at the start of a gradient background in an area frame for entity. The default is white.")  
GradientStart |  [GradientStart](GradientStart.md "The GradientStart property defines the edge of the area frame or entity from which to start shading the gradient background color. The shading ends at the opposite side.")  
DropShadowColor |  [DropShadowColor](DropShadowColor.md "The DropShadowColor property causes the area frame or entity to be displayed with a 4-pixel shadow of the specified color to the right and bottom of the object.")  
**Background Image Properties** |    
BackImage |  [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")  
Halign |  [Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.")  
Valign |  [Vertical Alignment](VALIGN_VerticalAlignment.md "The Vertical Alignment \(Valign\) widget property determines the vertical alignment of any data \(text or image\) in the widget.")  
Hscale |  [Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.")  
Vscale |  [Vertical Scaling](VSCALE_VerticalScaling.md "The Vertical Scaling \(Vscale\) property determines how an image is vertically scaled; valid only for Image data types.")  
PreserveAspect |  [Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times")  

**Related Information**  

[Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.")