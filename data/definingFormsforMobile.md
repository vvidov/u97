[📋 Table of Contents](../toc.md)

---

# Defining Forms for Windows CE Applications

When creating forms for mobile applications, it is recommended that you define templates that set the dimensions and properties as recommended in the these guidelines.

Consider the following when creating form components for mobile applications:

  * Set the dimensions of the form to match the displayable area of the device. This is normally 30 x 17 cells. However, if you have a panel or menu bar, or display the message line, you have less vertical room available. Using a dimension of 30 x 14 is advisable.

Uniface calculates form dimensions as character cells, rather than pixels. On Windows CE, the cell is fixed at 8x17 pixels for a QVGA screen and 16x34 pixels on a VGA screen. (On normal Windows platforms it is dependent on the default font size.)

![Note icon](../images/note_icon.gif)Note: The task bar, menu bar, and message line also have to fit into these dimensions, so the form height should actually be less. 

Device |  Pixels  |  Cells (Portrait) |  Cells (Landscape)  
---|---|---|---  
QVGA Pocket PC devices |  240 x 320 (Landscape: 320 x 240) |  30 x 14 |  40 x 9  
VGA Pocket PC devices |  480 x 640 (Landscape: 640 x 480) |  30 x 14 |  40 x 9  
  
  * Set the properties as follows:

Table 1. Properties for Mobile Form Components Property Type |  Property |  Recommend Value  |  Explanation  
---|---|---|---  
Component |  Library |  ApplicationLibrary |  Most forms in a mobile application require a special menu to provide easy access to the most common functionality. The library containing the menu must be specified.  
Form |  Menu Bar |  FormMenu |  Specify the form menu  
Panel Position |  Top |  If a panel is required, it is recommended that it be located at the top of the form. In this case, you should decrease the height of the form by 2 cells, to allow room for the panel.   
Geometry |  |  Specify the dimensions of the form, taking the panel dimension into account (if used).  
Window |  Modality & Attachment |  Modal, Attached |  In most cases, form components should be modal in a mobile application, because non-modal forms can obscure each other, and there is no easy way to navigate to an obscured form.  However, forms that contain a tab widget must be non-modal.  
Caption |  off |  Setting a caption adds a title bar to the component. This takes up extra room, since the title is already in the task bar.  
Resizable |  off |  Mobile components should be full screen, so allowing the user to resize the form is unnecessary.   
No scroll bars |  off |    
  
  * Unless the device has an easily usable keyboard (for example, typical on Pocket PC Phone devices), minimize the requirement to enter large amounts of data. Use widgets such as drop-down lists and check boxes that are easy to set using a stylus or programmable button menu.

  * If entity scroll bars are needed, set the dimensions of the entity as several cells less than the form dimensions to allow room for the scroll bar.

**Subtopics**

  * Defining Non-Maximized Forms for Windows CE  
Normal mobile applications have windows that are maximized and not resizable, and this is the default behavior of Uniface forms on mobile devices. It is possible to define non-maximized forms, but this is not standard mobile behavior.

**Related Information**  

User Interface Features Supported in Windows CE