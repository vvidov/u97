[📋 Table of Contents](../toc.md)

---

# Tab Offset

The Tab Offset property defines the number of character cells or pixels that the edge of the tab strip is from edges of the widget.

Attribute |  Value  
---|---  
Physical Property Name|  TabOffset  
Property Label|  Tab Offset  
Property Type|  String  
Dynamic?|  Yes  
Default|  0  
Valid Value|  Number {px}  
  
## Description

The tab offset is in character cells, unless the number is followed by px, in which case the offset is in pixels.

If TabsAlignment is set to right, and the total width of all the tabs does not exceed the width of the widget, the offset is calculated from the right edge of the widget. IN all other cases the offset is calculated from the left edge.

## Example: Left Tab Offset

The following Proc code sets the offset to 3 character cells. For clarity, a border is displayed by setting the Frame property to true. 

     vProperties = "" ; string variable to contain widget properties
    
    ; Create list of properties
    putitem/id vProperties,"taboffset","3"
    putitem/id vProperties,"frame","T"
    
    ;Assign propoperties list to field TAB
    $fieldproperties(TAB) = vProperties

By default, tabs in the tab strip are left aligned, so the offset is from the left.

Figure 1. Left Offset  
![Left-Aligned Tab Offset](../images/taboffset_left3.png)

## Example: Right Tab Offset

The following Proc code sets the TabOffset to 3 character cells and  TabsAlignment to right. For clarity, a border is displayed by setting the Frame property to true. 

Figure 2. Right Offset  
![Right Tab Offset](../images/taboffset_right3.png)

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")

**Related Information**  

Tabs Alignment