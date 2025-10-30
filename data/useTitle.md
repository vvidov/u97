[📋 Table of Contents](../toc.md)

---

# Caption

Displays the form window with a title bar. 

Attribute |  Value  
---|---  
Physical Property Name| Caption  
Property Type| Boolean  
Dynamic?|  No   
Default value| True for client/server, False for mobile   
  
Table 1. Values  Value  |  Meaning   
---|---  
True |  The form is displayed with a title bar. If a value is provided for the Title form property, this value is displayed in the title bar. Otherwise, the Name is displayed. ![Note icon](../images/note_icon.gif)Note: On mobile devices, the form is not maximized. This is not standard mobile behavior, and should usually be avoided.  
False |  No title bar is displayed, and the System Menu, Iconize, Maximize, and Close properties are also disabled.  
  
## Description

The Caption property determines whether the form window has a title bar.

![Note icon](../images/note_icon.gif)Note: Uniface takes the current MS Windows desktop settings for Active and Inactive Title Bar Text. To display Unicode characters, these properties must be set to a Unicode font, for example Arial Unicode MS. 

When a form is activated as a popup window, the Caption property is not applied. If the form is instantiated with InheritWinProps=True, the Caption property is applied only if it has been explicitly set to true.

**Subtopics**

  * [System Menu](systemMenu_SysMenu.md)  
Enables the system menu for this window.
  * [Maximize](maximize_Maximize.md)  
Determines whether the user can maximize and restore the size of the form or application shell window using the Maximize/Restore button in the title bar. 
  * [Iconize](iconize_CanIconize.md)  
Determines whether the user can minimize the form or application window can be minimized at run time, and enables the Minimize/Restore button in the title bar. 
  * [Close](close_apsCanClose.md)  
Determines how the application window is closed.
  * [Close](close_CanClose.md)  
Determines whether the user can close the form window by clicking the Close button in the title bar. 
  * [Dialog Type](DIALOG_TYPE.md)  
Determines whether the application window is treated as a Microsoft Windows dialog box, so the window is not resizable. 

**Related Information**  

[Title](TITLE_Title.md "Title displayed at runtime in the title bar of the form window or the browser tab of the server page. If not specified, specified, the component name is displayed.")

[Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

[System Menu](systemMenu_SysMenu.md "Enables the system menu for this window.")

[Iconize](iconize_CanIconize.md "Determines whether the user can minimize the form or application window can be minimized at run time, and enables the Minimize/Restore button in the title bar.")

[Maximize](maximize_Maximize.md "Determines whether the user can maximize and restore the size of the form or application shell window using the Maximize/Restore button in the title bar.")

[Close](close_CanClose.md "Determines whether the user can close the form window by clicking the Close button in the title bar.")