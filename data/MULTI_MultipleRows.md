[📋 Table of Contents](../toc.md)

---

# Multiple Rows

This widget property determines whether tabs are distributed over multiple rows if the width of all tabs together exceeds the width of the tab widget.

Attribute |  Value  
---|---  
Physical Property Name| Multi for Tab widget, Multiline for TabEx widget  
Property Type| boolean  
Dynamic?| Yes  
Default value| False  
  
## Description

By default, the tab strip is a single line that occupies the width of the widget. If the number of tabs exceeds the display area of the strip, scroll buttons are added the tab strip, enabling the user to scroll to the unseen tabs.

Figure 1. Tab Strip as Single Row, with Scroll Buttons  
![Single-line tab strip with scrolll buttons](../images/tabstrip_single.png)

When this property is selected (or set to true in Proc), the tab widget displays the tab strip with multiple rows.

Figure 2. Tab Strip with Multiple Rows  
![Multiline Tab Strip](../images/tabstrip_multiple.png)

## Example: Setting in Proc

     $fieldproperties(TAB)="multiline=true"

## Applies to

  * Tab

  * TabEx