[📋 Table of Contents](../toc.md)

---

# Menu

Set the font, color, and image properties for menus.

Default value:  |  None  
---|---  
File section:  |  [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")  
  
## Syntax

menu {=} umenu(PropertiesList)

## Arguments

  * PropertiesListsemi-colon delimited list of property-value pairs.

Table 1. Menu Properties . 

When a color property is not defined, the Windows default is used.

Property  |  Description  |    
---|---|---  
Font |  Font used for text in menus. |  [Font](menuFont.md "Name of a logical font, as specified in the \[screen\] section of the initialization file.")  
Color Properties |  Details  
BackColor |  Background color of drop-down menu and popup menus.  |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
BackColorSelect |  Background color of the selected menu item.  |  [Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.")  
BackColorSidebar |  Background color of the sidebar in drop-down and popup menus.  |  [BackColorSidebar](BackColorSidebar.md "Color to use as the background of the sidebar in a menu.")  
BackColorFill |  Style of the background color for the selected menu item: flat or gradient . |  [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
BorderColorSelect |  Color of the border around a selected menu item.  |  [BorderColorSelect](ColorSelectBorder.md "Color of the border around a selected menu item or panel button.")  
ForeColor |  Color of the text in menu items and separators in menus.  |  [Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).")  
ForeColorSelect |  Color of the text when the menu item is selected.  |  [Active Foreground Color](ForecolorSelect.md "The Active Foreground Color \(ForecolorSelect\) property defines the color of the label text when the button, tab, or menu item is selected.")  
ForeColorDisabled |  Color of the text when the menu item is disabled. |  [ForeColorDisabled](ForeColorDisabled.md "Color of the text when a menu item is disabled.")  
Image Properties |    
ImgSelect |  Image displayed as the selected menu item.  |  [Active Image](AcitveImage_ImgSelect.md "The ImgSelect \(Active Image\) property specifies the image to use when the button, tab, or menu item is selected.")  
ImgSidebar |  Image displayed as the side bar of a drop-down or popup menu. Overrides the BackColorSidebar property.  |  [ImgSidebar](menuImgSidebar.md "Image to use as background of the menu sidebar.")  
ImgSize |  Size used to display an image in front of the menu item. Uniface always reserves an area in front of a menu item for an image.  |  [Image Size](menuImgSize.md "Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.")  
  
## Description

Use the Menu setting control the appearance of menus in the application using colors or images.

![Tip icon](../images/tip_icon.jpg)Tip: Colors have a performance advantage over images.

![Important icon](../images/caution_icon.jpg)Important: Using the Menu setting bypasses the Windows theme manager, so you need to explicitly specify all the properties you want to control. For each color property that is not defined in the property string, the system-defined color is used, which gives menus a flat appearance. You can use the BackColorFill property to set the default to a gradient fill.

If menu item definitions specify images (displayed as icons in front of the text), these are only displayed if at least one menu property is set in the application .ini file. For example:

     ;usys.ini
    [application]
    Menu = umenu(backcolor=control)

It is advisable to define a font in the property string. If there is no font defined, the current Font0 is used to calculate the size of the menu. If this is changed, the menu size may become bigger or smaller than expected. 

     Menu=umenu(font=monomedium;backcolor=blue)

## Example: Setting Menu Properties

The following example sets the font, foreground, background, and selection colors for menus. (For readability, this example is formatted over several lines.)

    menu=umenu(font=SansMedium;backcolor=#fdfdfd;backcolorselect=#c0ddfc;
               forecolor=black;forecolorselect=green;bordercolorselect=#3399ff)

Figure 1. Result  
![Result of menu proeprties](../images/enhancedmenu1.png)