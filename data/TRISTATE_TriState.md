[📋 Table of Contents](../toc.md)

---

# Tri-State

Indicates whether the check box has three states (tri-state) or just two. 

Attribute | Value  
---|---  
Physical Property Name| TriState  
Property Type| boolean  
Dynamic?| Yes  
Default value| False  
  
## Description

If this property is selected, the check box has three states: 

  * On (selected, True)

  * Off (cleared, False)

  * Undetermined, or default, state (greyed with box selected). 

The three possible states for the check box are defined by the device translation table mnemonics VIEW_CHECK, VIEW_CHECK_OFF, VIEW_CHECK_NULL. The widgets video properties can be set by the $check_box assignment file setting. 

If cleared, this property only has the states On and Off.

## Applies to

[Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")