[📋 Table of Contents](../toc.md)

---

# Modality

Sets the form instance as modal or nonmodal.

Attribute |  Value  
---|---  
Physical Property Name| MODALITY  
Property Type| choice  
Dynamic?| Y  
Default value|   
Value |  Representation |  Description  
---|---|---  
MODAL| Modal|  Form instance is created as a modal instance. Once the form instance has been displayed on the screen, focus remains with this form instance or one of its child instances until the instance exits.   
NON-MODAL| Non-Modal|  Form instance is created as non-modal. Focus can move to another form through user action or by use of the setformfocus Proc statement.  Proc code in the Form Loses Focus and Form Gets Focus triggers determines if focus is allowed to shift from one form to another.   
  
## Description

When a modal form instance is created with newinstance, it is attached to the instance that created it. It may be activated by other components, but it remains attached to its parent.

The following statement starts a non-modal form to be used for inquiry: 

     newinstance "MYFORM", "QUERY", "MODALITY=NON-MODAL;QUERY=TRUE"

![Note icon](../images/note_icon.gif)Note:  When a non-modal form is tested from within the Uniface Development Environment, it is started as a modal form, overriding the property MODALITY=NON-MODAL that you have defined for the form. To test the form as a non-modal form, you should use the command line switch /tst; alternatively, you can create a small application that you can use for testing non-modal forms. 

By definition, a form started with the run statement is modal. 

![Note icon](../images/note_icon.gif)Note:  A form started with run is not considered a form instance; functions such as $instancename and $instanceparent do not return a value in this case