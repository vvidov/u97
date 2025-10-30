[📋 Table of Contents](../toc.md)

---

# Dynamic Label

Indicates whether the associated label for the widget's field is updated dynamically to reflect the object contained in the widget. 

Attribute | Value  
---|---  
Physical Property Name| Label  
Property Type| boolean  
Dynamic?| Yes  
Default value| False  
  
## Description

If selected (True), the contents of the widget's second subfield are automatically displayed in its associated label (if the label exists). 

For example, the Proc code drag=1;Label of drag is assigned to a drag widget, where the  ; character is a subfield separator. In this case, the value 1 (the first subfield) is assigned to the widget named drag, and the text Label of drag (the second subfield) is assigned to the associated dynamic label of the widget. 

If cleared (False), label is not dynamically updated (Default).__

## Applies To

[Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")