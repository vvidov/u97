[📋 Table of Contents](../toc.md)

---

# Use Detail Trigger

Determines whether the Detail trigger or the Value Changed trigger is activated when the user clicks the widget. 

Attribute | Value  
---|---  
Physical Property Name| V52  
Property Type| boolean  
Dynamic?| Yes  
Default value| False  
  
## Description

If this property is selected, the Detail trigger is activated. The value of the field is not changed and Uniface does not activate the Value Changed trigger. 

If this property is cleared, value is changed and the Value Changed trigger is activated (Default). 

Code the action associated with the check box in the appropriate trigger. Determine the state of the check box by testing its value. 

## Applies To

[Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")