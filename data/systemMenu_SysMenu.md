[📋 Table of Contents](../toc.md)

---

# System Menu

Enables the system menu for this window.

Attribute |  Value  
---|---  
Physical Property Name |  SYSMENU  
Property Type |  Boolean  
Dynamic? |  No   
Default value |  True if Window Type is Normal  
Valid values |  True | False  
  
Table 1. Values  Value  |  Meaning   
---|---  
True |  The title bar contains a button in the left corner, enabling the user to access the Windows system menu.  On mobile devices, this setting has no effect.   
False |  The system menu is disabled and cannot be displayed.   
  
## Description

When the system menu is disabled, it is also not possible to use keystrokes to iconize, maximize, or minimize the window. You can close the window using Ctrl+F4, but there is no Close button. The title bar contains no buttons to perform these actions. 

If the Caption property is False, the System Menu property cannot be set.