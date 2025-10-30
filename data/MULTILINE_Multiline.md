[📋 Table of Contents](../toc.md)

---

# Multiline

Determines whether the data in the widget is displayed on more than one line, and whether carriage returns can be used when entering data. 

Attribute | Value  
---|---  
Physical Property Name| Multiline  
Property Type| boolean  
Dynamic?|    
Default value|    
  
## Description

If selected, the widget can be longer than one line and carriage returns are allowed. Otherwise, the widget is a single line. 

By default, the Multiline property is selected. You can modify the default by setting multiline=off for the widget in the .ini file.

Vertical or horizontal scroll bars are displayed for a multiline widgets only if the Vertical Scroll Bar and Horizontal Scroll Bar properties are selected

The No Display (NDI) syntax definition is not supported in a multiline widgets. 

The Multiline definition is not the same as the Automatic Word Wrap property, which determines whether Uniface wraps the data automatically. 

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * Rich Edit Box