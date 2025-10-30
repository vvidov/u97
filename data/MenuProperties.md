[📋 Table of Contents](../toc.md)

---

# Menu Properties

Menu properties enable you to control the appearance of menus using the font, colors, and images. They are applicable only for Windows applications and are defined by the menu logical in the [application] section of the application initialization file (usys.ini).

You can set the default colors to use for the background and text, as well as other colors to indicate which item is selected, or items that are disabled in the current context. 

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
  
![Important icon](../images/caution_icon.jpg)Important: Using the Menu setting bypasses the Windows theme manager, so you need to explicitly specify all the properties you want to control. For each color property that is not defined in the property string, the system-defined color is used, which gives menus a flat appearance. You can use the BackColorFill property to set the default to a gradient fill.

## Example: Setting Menu Properties

The following example sets the font, foreground, background, and selection colors for menus. (For readability, this example is formatted over several lines.)

    menu=umenu(font=SansMedium;backcolor=#fdfdfd;backcolorselect=#c0ddfc;
               forecolor=black;forecolorselect=green;bordercolorselect=#3399ff)

Figure 1. Result  
![Result of menu proeprties](../images/enhancedmenu1.png)

## Highlighting a Selection

You can use BackColorSelect to specify a color or ImgSelect to specify an image to highlight the item that has focus.

![Tip icon](../images/tip_icon.jpg)Tip: When defining the appearance of menus, keep in mind that colors have a performance advantage over images.

If you specify a small image, it is automatically stretched to fit the width of the menu. For example, the image yellow.png is very small:

![Small yellow image for menu or tab](../images/yellow.png)

     menu=umenu(font=SansMedium;imgselect=@yellow.png)

In the displayed menu, it is expanded.

Figure 2. Menu with ImgSelect Property   
![Menu with image as selection highlight](../images/menuWithImgSelect.png)

## Menu Sidebar

By default, menus in Windows have a sidebar to the left of the menu items (or to the right if the application is configure for a right-to-left locale). This space is reserved to display an image or checkmark associated with the menu item. A separate color or image can be defined or the sidebar. 

You can use the BackColorSidebar to define an alternative color for this sidebar, or the ImgSidebar to specify an image.

     menu=umenu(font=SansMedium;imgsidebar=@bluevertical.png)

Figure 3. Menu with Images for Sidebar and Selection  
![Menu with Images for Sidebar and Selection](../images/menuWithImgSidebar.png)

**Related Information**  

Menu