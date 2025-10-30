[📋 Table of Contents](../toc.md)

---

# Predisplay

Location for handling the processing that should occur before a menu or menu item is displayed.

Characteristic |  Description  
---|---  
Trigger abbreviation|  PDIS  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Predisplay trigger is activated for each item on a menu (or menu bar) before that menu is displayed. The trigger is also activated if a keyboard accelerator is used. 

For a horizontal menu bar, the Predisplay trigger of each menu in the menu bar is activated when the menu bar is activated. This can be either in response to a ^PULLDOWN function or when the form is initially displayed due to an edit or display statement. 

For other menus and menu items, the Predisplay trigger for each menu item is activated when the menu is initially selected. For efficiency reasons, the trigger is not reactivated while menus are still active. 

## Description

Use this trigger to enable or disable the menu item. You can affect the appearance of the menu item or to determine its current status using the Proc functions $check, $disable, and $hide. 

For dynamic menus (inline menus), use the Predisplay trigger to set the contents of the menu. The trigger must contain an $inlinemenu instruction that generates dynamic menu items. 

You should not use statements that change the active path or that affect the screen in this trigger. In addition, you should not include long operations in this trigger because the menu focus may have been lost earlier. 

**Related Information**  

[Option](Option_1.md "Location for handling the processing that should occur after a menu item is selected.")