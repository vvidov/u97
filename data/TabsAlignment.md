[📋 Table of Contents](../toc.md)

---

# Tabs Alignment

The Tabs Alignment widget property determines how tabs in a horizontal strip are aligned.

Attribute |  Value  
---|---  
Physical Property Name|  TabsAlignment  
Property Label|  Tabs Alignment  
Property Type|  String  
Dynamic?|  Yes  
Default|  Left  
Valid Values|  Left | Center | Right  
  
## Example: Right-Aligned Tab Strip

If Tabs Alignment is set to right, the tabs in the tab strip are aligned to the right of the widget.

     $fieldproperties(TAB) = "TabsAlignment=right"

Figure 1. Tabs Right-Aligned in Tab Strip  
![Right-Aligned Tab Strip](../images/tabs_rightaligned.png)

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")