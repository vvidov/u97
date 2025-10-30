[📋 Table of Contents](../toc.md)

---

# TakeFocus

Correctly sets focus to the OCX control, without requiring the user to first click on the control.

Attribute | Value  
---|---  
Physical Property Name| TakeFocus  
Property Type| boolean  
Dynamic?| Yes  
Default value| True  
  
## Description

When the OCX control is activated, the focus is first set to the OCX container window and then to the control itself. 

In some cases this causes the control to work incorrectly, and it only works after the user has activated it with a mouse click. For example, in the Microsoft calendar control, when the focus is on a Uniface field and you click on the month drop-down, another click is required to open the drop-down. In this case, to have the control work correctly, set TakeFocus to False.

## Applies To

  * [OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")