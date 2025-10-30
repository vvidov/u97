[📋 Table of Contents](../toc.md)

---

# No Display Character

Specifies the character to be echoed to the screen if the entered text should not be echoed.

Attribute | Value  
---|---  
Physical Property Name| NoDisplay  
Property Type| range  
  
## Description

Use this field for widgets in which the data should not be echoed to the screen exactly as entered, for example, in a password field. 

Enter the decimal value of the ASCII character to be displayed as text is entered or click ... to select a character. The specified character you enter here is the character that Uniface echoes to the edit box instead of the entered text. The default value is a bullet (decimal 165). 

This property is only relevant when the field syntax definition includes NDI.

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * Rich Edit Box