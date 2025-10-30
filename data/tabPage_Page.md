[📋 Table of Contents](../toc.md)

---

#  Contained Window

A contained window is a secondary, non-modal window that displays a form in a form container widget, or as a tab in a tab widget. 

## Description

Use the Form Container widget to nest one form inside another. 

Use the TabEx or Tab widgets to display a contained form as a tab. 

To display the form as a Tab or in a Form Container, set the Window Type to Contained. The following properties are then automatically set, and cannot be modified:

Property |  Value  
---|---  
Caption |  False  
Resizable |  False  
Modality & Attachment |  Non-modal, Attached  
Overlay Previous Form |  True  
  
![Note icon](../images/note_icon.gif)Note: A contained form with split bars should have a layout that fits the widget, otherwise the runtime form instance may be larger than the limits defined by the split bars. For example, don't make the contained form fit in a portrait Tab widget and later use it in a landscape Form Container. Uniface does not store the layout of split bars when they are placed on a contained form. 

**Related Information**  

[Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form.")

Tab

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")