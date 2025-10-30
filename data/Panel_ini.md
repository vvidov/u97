[📋 Table of Contents](../toc.md)

---

# Panel

Set the color and border properties for all panels and toolbars in the application.

Default value:  |  None  
---|---  
File section:  |  [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")  
  
## Syntax

panel {=} upanel(PropertiesList)

## Arguments

  * PropertiesListsemi-colon delimited list of property-value pairs.

Table 1. Panel Properties . 

When a color property is not defined, the Windows default is used.

Property  |  Description  |  More Information  
---|---|---  
BackColor |  Background color of the panel and panel buttons.  |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
BackColorFill |  Style of the background color: flat or gradient. |  [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
BackColorHover |  Color of the panel button when the mouse hovers over it. |  [Hover Background Color](ColorHover.md "The Hover Background Color property defines the color of a tab or panel button when the mouse hovers over it.")  
BackColorLocked |  Color of the button when the it is selected and stays depressed. |  [BackColorLocked](BackColorLocked.md "Color of the panel button when it is selected and stays selected.")  
BackColorSelect |  Background color of the selected panel item.  |  [Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.")  
BorderColorHover |  Color of the border when the mouse cursor rests on a panel button.  |  [BorderColorHover](BorderColorHover.md "Color of the border when the mouse cursor rests on a panel button")  
BorderColorLocked |  Color of the panel button border when it is selected and stays selected. |  [BorderColorLocked](ColorLockedBorder.md "Color of the panel button border when the button stays depressed.")  
BorderColorSelect |  Color of the border around a selected panel button.  |  [BorderColorSelect](ColorSelectBorder.md "Color of the border around a selected menu item or panel button.")  
  
## Description

Use the Panel setting control the appearance of all panels and toolbars in the application. The specified properties are only applied if the ButtonStyle setting is set to 9 (user-defined). For example:

     ;usys.ini
    [application]
    Panel = upanel(backcolor=control)
    
    [upi]
    ButtonStyle=9

![Important icon](../images/caution_icon.jpg)Important: Using the Panel setting bypasses the Windows theme manager, so you need to explicitly specify all the properties you want to control. 

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")

[ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.")