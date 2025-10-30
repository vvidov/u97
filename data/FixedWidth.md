[📋 Table of Contents](../toc.md)

---

# Fixed Tab Width

The FixedWidth widget property determines whether the biggest label in tab set defines the tab size used for all tabs, or the tab size varies with its label.

Attribute |  Value  
---|---  
Physical Property Name| FixedWidth  
Property Type| boolean  
Dynamic?| Yes  
Default value|  True  
Values |  Description  
---|---  
True|  All tabs have the same size, based on the tab with the longest label text.   
False|  Each tab is sized according to its label text.   
Undetermined, default state|  The default is determined by the .ini file setting.  
  
## Description

![Note icon](../images/note_icon.gif)Note: If you want to set a fixed tab width that is not dependent on the length of the label text, you can use the Tab Width property or the Justified property; if defined, either property overrides Fixed Tab Width.

The FixedWidth property is not applicable if the Tab Orientation is set to stack or accordian. in this case, the width of the tabs is the full width of the widget. 

## Example: Fixed Tab Width

By default, FixedWidth is true, so the label size is fixed:

Figure 1. Fixed Tab Size  
![Tabs with fixed width](../images/tabwidth_fixed.png)

## Example: Variable Tab Width

If FixedWidth is set to false, the size of tabs varies with the length of the label.

Figure 2. Variable Tab Width  
![Tabs with variable tab width](../images/tabwidth_variable.png)

## Applies to

  * Tab

  * TabEx

**Related Information**  

Tab Width

Justified