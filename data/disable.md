[📋 Table of Contents](../toc.md)

---

# $disable

Return or set the _selectable_ status of a menu item. 

$disable

$disable = Expression

set | reset $disable

## Return Values

Value  |  Meaning   
---|---  
0  | Menu item is selectable  
1  | Menu item is currently not selectable  
  
If an error occurs, $procerror contains the exact error. 

## Use

Allowed only in the Predisplay trigger of form components (and in service, session service, entity service, and report components that are not self-contained).

## Description

The function $disable is used to make a menu item selectable or unselectable: 

  * Set the value to 1 to make the menu item unselectable; the menu accelerator key is also disabled. An unselectable menu item appears dimmed when the menu is displayed. 

  * Set the value to 0 to make the menu item selectable. 

You can also use $disable as the target in the left side of an assignment. For example: 

    $disable=!$disable

Since $disable is essentially a Boolean function, when _Expression_ evaluates to a nonzero value, $disable becomes 1. 

The following example makes a menu item unselectable: 

    ; trigger: Predisplay
    set $disable

**Related Information**  

reset

set

[$check](check.md "Return or set the checked status of a menu item.")

$hide

Option

Predisplay