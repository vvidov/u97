[📋 Table of Contents](../toc.md)

---

# List View Style

Format of data is displayed in the List View.

Attribute | Value  
---|---  
Physical Property Name| ListView  
Property Type| choice  
Dynamic?| Yes. However, it is _not_ dynamic if it is initially disabled.  
Default value| True  
Value | Representation | Description  
---|---|---  
R| Detail| Uses the setting in the .ini file. If no entry is specified, the system default is used or Details.   
L| List| Displays tree items in a list. Columns are not displayed.   
I| Icons| Displays labeled icons.   
  
## Description

This property is disabled if the List View check box in the Define Tree Properties dialog box is not not selected.

![Note icon](../images/note_icon.gif)Note: The List View check box in the Define Tree Properties dialog box is not the same as the ListView property in Proc

## Applies To

Tree

$fieldproperties = "ListView = I"

**Related Information**  

[List Only](ListOnly.md "Indicates whether a list view is displayed in the tree widget.")