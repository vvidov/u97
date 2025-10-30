[📋 Table of Contents](../toc.md)

---

# Sort Alphabetically

Specify whether the items in this widget are sorted alphabetically when displayed at run time. 

Attribute | Value  
---|---  
Physical Property Name| Sort  
Property Type| boolean  
Dynamic?| No  
Default value| False  
  
## Description

If selected, items are sorted alphabetically by each item's representation. Natural language sorting is used. 

If cleared, items are presented in the order defined in the ValRep list (Value and Representation properties). 

## Applies To

  * [Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.")

  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")

  * [List Box](List_box.md "The list box widget represents a field as a permanently open list of possible values, of which one or more can be selected.")

For example, given a ValRep list, users would get the following results if they entered `ab` into a list box in Microsoft Windows: 

    a=abe;b=barry;c=carob;d=baguette

  * If Sort Alphabetically is True, abe would be selected, because the search is based on the entire string entered by the user. 

  * If Sort Alphabetically is False, barry would be selected, because the search is based exclusively on the last character entered by the user. If the user entered b again, the selection would jump to baguette, as that is the next list item matching the users input. 

This behavior is specific to Microsoft Windows and can differ on other platforms.