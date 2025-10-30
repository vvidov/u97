[📋 Table of Contents](../toc.md)

---

# Vertical Scroll Bar

Determines whether a vertical scroll bar is displayed for this widget. 

Attribute |  Value  
---|---  
Physical Property Name| VScroll  
Property Type| boolean for EditBox or choice for Picture  
Dynamic?| Depends on widget  
Default| False for EditBox, Automatic for Picture  
Value |  Description  
---|---  
Automatic|  A vertical scroll bar is only displayed when the image is larger than the field as it is painted on the form (Default).   
True|  A vertical scroll bar is always displayed with the image.   
False |  No vertical scroll bar is displayed.   
  
## Description

If selected, a vertical scroll bar is displayed for this widget. Otherwise, the widget has no vertical scroll bar (Default). 

For edit boxes, a scroll bar can only be used if the Multiline property is selected. The Dynamic property determines whether scroll bars are always visible, or only when the field has focus. 

For Picture widgets, the Vertical Scroll Bar property is dynamic.

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * [Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.")

  * [Picture](Picture_1.md "The picture widget displays an image.")

  * [Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.")