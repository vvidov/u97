[📋 Table of Contents](../toc.md)

---

# PanelType

Enables or disables the session panel, and controls its position. 

PanelType=On | No | Top | Left | Bottom | Right | Floating | None

Default value:  |  Floating  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
Tab and Property in Setup utility:  |  Miscelaneous: Panel Type  
  
## Description

When PanelType is set to No or None, the session panel is disabled and cannot be shown or hidden using the ^ATTRIBUTE structure editor function (`[Gold X]`). To enable the session panel, set it to any of the other values. 

If the setting is not present, the session panel is displayed as a floating panel.

![Note icon](../images/note_icon.gif)Note: In the default Uniface installation, PanelType in usys.ini is set to No.

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")

Session Panel