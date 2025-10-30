[📋 Table of Contents](../toc.md)

---

# Source Feedback

Controls the feedback the user receives during drag-and-drop operations.

Attribute |  Value  
---|---  
Physical Property Name| SourceFeedback  
Property Type| choice  
Dynamic?| Yes  
Default value| Icon  
Representation |  Description  
---|---  
(default) |  Use the functionality specified in the .ini file.   
Icon|  The mouse pointer is a monochrome version of the bitmap shown by the widget (Default). This means the bitmap and pointer must be the same size, 32x32 pixels.  Microsoft Windows icon files are especially suitable for this, as they include a transparency mask. (Default).   
Single|  The mouse pointer is a generalized single object icon.   
Multi|  The mouse pointer is a generalized multiple object icon.   
Bitmap|  The mouse pointer is the bitmap specified in the [Bitmap](BITMAP_NAME.md "Name of the bitmap if Source Feedback is set to Bitmap.") field.   
  
## Applies To

[Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.")