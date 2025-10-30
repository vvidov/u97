[📋 Table of Contents](../toc.md)

---

# $hide

Return or set the display status of a menu item. 

$hide

$hide = Expression

set | reset $hide

## Return Values

Table 1. Values returned in $hide Value  |  Meaning   
---|---  
0  |  Menu item is displayed  
1 |  Menu item is hidden and the menu accelerator for the item is disabled.   
  
## Use

Allowed only in the Predisplay trigger of menu items.. 

## Description

The function $hide controls whether the current menu item is displayed: 

**Related Information**  

[$check](check.md "Return or set the checked status of a menu item.")

[$disable](disable.md "Return or set the selectable status of a menu item.")

reset

set

Predisplay