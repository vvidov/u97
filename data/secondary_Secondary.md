[📋 Table of Contents](../toc.md)

---

# Secondary Window

A secondary window can be displayed or moved outside the bounds of the application shell. It is usually associated with a primary window, and is used to contain information that is dependent on an object in the primary window. 

## Description

A secondary window can have a title bar, but it cannot be minimized or maximized, and it cannot have a system menu.

You can set the Modality & Attachment properties for a secondary window. 

![Note icon](../images/note_icon.gif)Note: If you choose Modal, Attached, other forms in the application cannot be accessed until the secondary window is closed. 

To display the form in a secondary window, set the Window Type to Secondary. This sets the following properties:

Property |  Value  
---|---  
System Menu, |  False  
Iconize |  False  
Maximize |  False  

**Related Information**  

[Defining Non-Maximized Forms for Windows CE](definingnonMaximizedFormsforMobile.md "Normal mobile applications have windows that are maximized and not resizable, and this is the default behavior of Uniface forms on mobile devices. It is possible to define non-maximized forms, but this is not standard mobile behavior.")