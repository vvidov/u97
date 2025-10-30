[📋 Table of Contents](../toc.md)

---

# Alignment

Indicate how Uniface aligns data in the field. 

Table 1. Alignment Property  |  Description   
---|---  
(default) | Use system defaults  
Left-Aligned  |  The default for all fields except boilerplate fields, for which the default is center-aligned.   
Center-Aligned  |  The default for boilerplate fields. When selected, all data is aligned in the center.  When used in an edit box, the text is not scrolled to show the text in the center of the field when the text is longer than the field width.   
Right-Aligned  |  Uniface aligns the data from the right.   
Decimal-Aligned  |  Uniface aligns the data around the decimal point or comma, as defined in the format for the field.   
  
![Note icon](../images/note_icon.gif)Note: Due to limitations in the underlying Windows controls, right-alignment and center-alignment are turned off in edit box or multiline edit box fields that are too small to display the data and that have the Automatic Word Wrap or Transparency properties selected.