[📋 Table of Contents](../toc.md)

---

# InheritWinProps

Determines whether the popup window inherits the window properties that have been explicitly defined for the form.

Attribute  |  Value   
---|---  
Physical Property Name  |  InheritWinProps  
Property Type  |  Boolean   
Dynamic?  |  Yes   
Default  |  False  
Valid Values  |  Truethe window properties that have been explicitly set for the form are inherited. Falsethe form's window properties are set to the defaults for a popup window. For more information, see Popup Window.  
  
## Description

This property can only be set when using the newinstance Proc statement to create a component instance in a popup window. 

## Example: InheritWinProps

For example, the following codes activates a form in a popup window to the right of the field, and inherits other window properties:

     ;DETAIL trigger of FLD1
    newinstance DETAIL_FRM, "Details", "windowtype=popup;InheritWinProps=true;position=BOTTOMRIGHT_UPRIGHT"
    activate "Details"

If DETAIL_FRM is defined as a normal form, with the Caption and Close properties selected, the popup form will be displayed with a title bar that has a close button. 

![Popup form with inherited properties](../images/popupFormInheritWinProps.png)

## Applies To

Popup Window