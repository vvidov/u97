[📋 Table of Contents](../toc.md)

---

# Target Feedback

Action performed by dropping on object on this target.

Attribute | Value  
---|---  
Physical Property Name| TargetFeedback  
Property Type| choice  
Dynamic?| True  
Default value| Copy  
Value | Representation | Description  
---|---|---  
|  (default)|  Use the functionality specified in the .ini file.   
| Copy| Copies the object on this target is similar to a copy operation; the source object is not affected and the mouse pointer shows a small plus (+) sign (Default).   
| Move| Moves the object dropped on this target. The source is hidden and the mouse pointer does not show a small plus sign (+).   
|  Copy and Move | Dragging an object onto this target acts as Move. Pressing Ctrl while dragging acts as Copy.   
  
## Applies To

[Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")