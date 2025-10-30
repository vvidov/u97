[📋 Table of Contents](../toc.md)

---

# Auto Select

Specify whether the text in the widget is selected when the field gets focus. 

Attribute | Value  
---|---  
Physical Property Name| AutoSelect  
Property Type| boolean  
Dynamic?| Yes  
Default| False  
  
## Description

If selected (True or on), all the text in the widget is selected when the field gets focus.

![Note icon](../images/note_icon.gif)Note: In usys.ini, this property is set on for the Combo Box, Edit Box, and Sping Button, overriding the default value.

## Applies To

  * Edit Box

  * Combo Box

  * Rich Edit Box

  * Spin Button

## Edit Box

If Auto Select  is True, the user can replace the entry by typing in the new data. Using any non-alphanumeric keys, such as the cursor keys, causes the text to be deselected. 

If Auto Select  is False, or if the field received focus by clicking the mouse, the insertion point is placed at the beginning of the text with no data selected. 

## Combo Box

Even if Auto Select is True, it does not take effect when returning from a form that was started in the Start Modification trigger. 

## Spin Button

All the text in the spin button is selected when the field gets focus, or when it is incremented or decremented (Default).