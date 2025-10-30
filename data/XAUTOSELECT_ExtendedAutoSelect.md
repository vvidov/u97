[📋 Table of Contents](../toc.md)

---

# Extended Auto Select

Determines whether all the text in the current field is selected if it gets focus using the $prompt Proc function

Attribute | Value  
---|---  
Physical Property Name| XAutoSelect  
Property Type| boolean  
Dynamic?| Yes  
Default| False  
  
## Description

The Extended Auto Select property has effect only if Auto Select is on. By default, it is cleared .

If selected, all the text in the widget is selected when the field gets focus as a result of $prompt to the current field. 

## Applies To

  * [Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.")

  * [Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.")

**Related Information**  

[$prompt](prompt.md "Return or set the position for the cursor when the current Proc module ends.")

[Auto Select](AUTOSELECT_AutoSelect.md "Specify whether the text in the widget is selected when the field gets focus.")