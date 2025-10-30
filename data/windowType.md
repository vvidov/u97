[📋 Table of Contents](../toc.md)

---

# Window Type

Specify the type of window used to display the form.

Attribute  |  Value   
---|---  
Physical Property Name  |  WindowType  
Property Type  |  String   
Dynamic?  |  Yes for some values when creating a component instance with newinstance  
Default Value |  Normal  
  
Table 1. Valid Values  Value  |  Description   
---|---  
Normal |  Fully-customizable window; all other window properties can be set.  
Dialog |  Modal, non-resizable window used to display forms as dialog boxes. For more information, see [Dialog Window](dialogWindow_Dialog.md "A dialog window is a modal, non-resizable window used to display forms as dialog boxes, which are typically used to display or retrieve a limited amount of information.").  
Primary |  Non-modal window that cannot be moved outside the startup shell. For more information, see [Primary Window](primary_MDI.md "Display the form or startup shell in a primary window.").  
Secondary |  Window that can be displayed outside the application window. It usually contains information that is dependent on an object in the primary window. For more information, see [Secondary Window](secondary_Secondary.md "A secondary window can be displayed or moved outside the bounds of the application shell. It is usually associated with a primary window, and is used to contain information that is dependent on an object in the primary window.").  
Contained |  Secondary, non-modal window that cannot be resized. It enables the form to be displayed in a Tab widget or Form Container widget. For more information, see [Contained Window](tabPage_Page.md "A contained window is a secondary, non-modal window that displays a form in a form container widget, or as a tab in a tab widget.").  
Popup |  Secondary, non-modal window that can pop up or drop down from a specified position in a widget. For more information, see [Popup Window](PopupWindow.md "A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.").  
  
## Description

The value of the Window Type property determines the other properties that can be set. If the Window Type is Normal, all other window properties can be set. Other values restrict the availability of other window properties.

![Note icon](../images/note_icon.gif)Note:  To change the default settings for other window elements, such as the active title bar, active window border, and so on, you can use the Microsoft Windows Control Panel or the Unix XResources. 

## Setting Window Type in Proc

When creating a component instance of a form using newinstance, it is possible to specify windowtype=popup as one of the component instance properties. For more information, see [newinstance](newinstance.md "Creates a new instance of a component.").

**Subtopics**

  * [Dialog Window](dialogWindow_Dialog.md)  
A dialog window is a modal, non-resizable window used to display forms as dialog boxes, which are typically used to display or retrieve a limited amount of information.
  * [Primary Window](primary_MDI.md)  
Display the form or startup shell in a primary window.
  * [Secondary Window](secondary_Secondary.md)  
A secondary window can be displayed or moved outside the bounds of the application shell. It is usually associated with a primary window, and is used to contain information that is dependent on an object in the primary window. 
  * [Contained Window](tabPage_Page.md)  
A contained window is a secondary, non-modal window that displays a form in a form container widget, or as a tab in a tab widget. 
  * [Popup Window](PopupWindow.md)  
A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.

**Related Information**  

[Defining a Single Document Interface (SDI)](definingSDIForms.md "By default, Uniface forms use a Multiple Document Interface \(MDI\), but it is possible to set window properties to force Single Document Interface \(SDI\) behavior.")