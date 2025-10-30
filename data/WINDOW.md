[📋 Table of Contents](../toc.md)

---

# Window

Sets the representation properties that control the background color or image to be used in all windows of the application.

WINDOW=uwindow(Properties)

## Arguments

Propertiessemi-colon delimited list of property-value pairs.

Table 1. Window Properties Physical Property Name |  Property  
---|---  
BackColor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
BackImage |  [Background Image](backimage.md "Image used as background for the application window, form, entity, or area frame.")  
ForeColor |  [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).")  
HAlign |  [Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.")  
VAlign |  [Vertical Alignment](VALIGN_VerticalAlignment.md "The Vertical Alignment \(Valign\) widget property determines the vertical alignment of any data \(text or image\) in the widget.")  
Hscale |  [Horizontal Scaling](HSCALE_HorizontalScaling.md "The Horizontal Scaling \(Hscale\) property determines how the image is horizontally scaled; valid only for Image data types.")  
VScale |  [Vertical Scaling](VSCALE_VerticalScaling.md "The Vertical Scaling \(Vscale\) property determines how an image is vertically scaled; valid only for Image data types.")  
PreserveAspect |  [Preserve Aspect Ratio](PRESERVEASPECT_PreserveAspectRatio.md "The Preserve Aspect Ratio \(PreserveAspect\) whether the aspect ratio of the image is preserved at all times")  
  
Default value:  |  None  
---|---  
File section:  |  [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")  
  
## Description

Default properties defined here can be overridden by entity definitions and the $windowproperties Proc function.

Setting the background color:

     [application]
    window=uwindow(backcolor=steelblue)

Setting the background image to a glyph:

     [application]
    window=uwindow(backimage=^I_OK)

Setting the background image to an image on the file system:

     [application]
    window=uwindow(backimage=@flower.jpg)

![Note icon](../images/note_icon.gif)Note: Although it is possible to specify an absolute path to an image, it is preferable to specify a relative path using the [Images](IMAGES.md "Specifies the name of the directory where image files are stored. You can specify more than one directory by using a comma-separated list.") setting in the [paths] section. 

Setting the background color and image, and the alignment and scaling properties of the background image.

     window=uwindow(backcolor=blanchedalmond;backimage=@blue_banner.jpg;valign=top;halign=left;hscale=100;vscale=100)