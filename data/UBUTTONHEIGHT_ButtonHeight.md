[📋 Table of Contents](../toc.md)

---

# Height

Height of the panel button

Attribute | Value  
---|---  
Physical Property Name| UBUTTONHEIGHT  
Property Type| numeric  
  
## Description

This property is only applicable on Unix. It is ignored on Microsoft Windows.

By default, the button height is interpreted as the number of (character) lines.

## Panel Buttons

In Microsoft Windows, the buttons on a panel are scaled to fit whatever is specified for the buttons setting in the [SCREEN] section of the application's initialization file. 

The definitions in the button size fields are ignored In Unix, the definitions you create in the button size fields are recognized, and you can specify the size of the buttons in character positions. If you leave these fields blank, Uniface takes the length of the panel button function with the most character positions (the longest) in your current definitions, and makes that size the fixed button for the panel. 

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")