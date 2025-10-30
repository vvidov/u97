[📋 Table of Contents](../toc.md)

---

# Automatic Word Wrap

Determines whether word wrapping is automatically enabled. 

Attribute | Value  
---|---  
Physical Property Name| WordWrap  
Property Type| boolean  
Dynamic?| No  
Default Value| False  
  
## Description

If selected, word wrapping is enabled. This also disables the horizontal scroll bar. 

In an edit box that has a depth of only one line, selecting this property only works if the edit box also has the Multiline property selected and the Horizontal Scroll Bar cleared. 

The Automatic Word Wrap property is not the same as the Multiline property, which makes it possible to enter carriage returns. A multiline edit box without Automatic Word Wrap cannot wrap words onto the next line. 

Word wrapping is not applied if the field layout Alignment property is set to Right-aligned (RGT) or Center-aligned (CTR). 

![Note icon](../images/note_icon.gif)Note: For a center-aligned edit box that contains a field value longer than the field size, the contents will not be scrolled to show the field value in the center of the field. 

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * [Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.")