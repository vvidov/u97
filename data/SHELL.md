[📋 Table of Contents](../toc.md)

---

# Shell

Sets the default properties of the Windows application startup shell. 

Shell=ushell(Properties)

## Arguments

Propertiessemi-colon delimited list of property-value pairs. The following properties can be set:

Property |  Technical Property Name  
---|---  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor  
[Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.") |  BackImage  
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor  
[Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.") |  HAlign  
Vertical Alignment |  VAlign  
[Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.") |  Hscale  
Vertical Scaling |  VScale  
[Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times") |  PreserveAspect  
[MessageLine](messageline.md "The MessageLine property determines whether the message line is displayed at the bottom of the application window. This is used to display non-obtrusive messages to the user.") |  MessageLine  
  
Default value:  |  None  
---|---  
File section:  |  [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")  
  
## Description

Default properties defined here can be overridden by startup shell definitions and the $applproperties Proc function.

## Example: Setting Shell Properties

Setting the background color and image, and the alignment and scaling properties of the background image:

     [application]
    shell = ushell (backimage=@largeLogo.jpg;valign=top;halign=left;hscale=80;vscale=80; backcolor=ivory)

**Related Information**  

[$applproperties](applproperties.md "Set the representation properties of the startup shell.")