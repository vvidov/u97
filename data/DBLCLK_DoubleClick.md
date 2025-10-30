[📋 Table of Contents](../toc.md)

---

# Double-Click

Determines how Uniface reacts when the user double-clicks in this widget. 

Attribute |  Value  
---|---  
Physical Property Name| DblClk  
Property Type| choice  
Dynamic?| Yes  
Default|    
Value |  Representation |  Description  
---|---|---  
 | (default) |  Use the setting specified in the .ini file.   
SELWORD| Select Word |  Select an entire word. (Default).  In the spin button, this selects the contents of the widget.  
DETAIL| Detail|  Activate the Detail trigger.   
  
## Description

This property applies only to a mouse double-click. Using ^DETAIL in a widget via the keyboard activates the Detail trigger regardless of the Double-Click property value. 

For the Color Box widget, you can set this property in the More Properties dialog.

## Applies To

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")
  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")
  * Edit Box
  * Rich Edit Box
  * Spin Button