[📋 Table of Contents](../toc.md)

---

# No Form Scrollbars

Controls whether scrollbars are displayed on the form at runtime, if necessary.

Attribute |  Value  
---|---  
Physical Property Name| noformscroll  
Property Type| Boolean  
Dynamic?| No   
Default value| False  
  
Table 1. Values  Value  |  Meaning   
---|---  
True |  Horizontal and vertical scroll bars are _not_ displayed on the form.   
False |  Horizontal and vertical scroll bars are displayed on the form.   
  
## Description

This property removes or enables the scrollbars of any type of form, including normal, overlay, contained, and popup forms. 

![Note icon](../images/note_icon.gif)Note: Scrollbars are not automatically added if the layout is dynamically changed using $paintedfieldproperties.

Set this property to True if you are using a grid widget on the form, and the volume of data that fills the grid causes scroll bars to appear for the grid. 

**Related Information**  

Window Type