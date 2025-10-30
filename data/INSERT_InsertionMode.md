[📋 Table of Contents](../toc.md)

---

# Insertion Mode

Specify whether the user can dynamically modify the contents of the combo box by having their typed input automatically inserted into the list of predefined items. 

Attribute | Value  
---|---  
Physical Property Name| Insert  
Property Type| choice   
Dynamic?| No  
Default value| " "  
Value | Description  
---|---  
(default)|  Use the setting specified in the .ini file (Default).   
None|  No entries are added to the list.   
Unique|  The input should only be added if the entry is unique (ignoring case).   
Always|  The entry should be added regardless of whether or not it is unique. This setting is useful when using a combo box as a history list.   
  
## Applies to

[Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")