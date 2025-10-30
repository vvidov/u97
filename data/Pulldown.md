[📋 Table of Contents](../toc.md)

---

# pulldown

Activate or load the specified menu bar. 

pulldown/load MenuBar

pulldown {MenuBar} 

## Switches

/loadloads a menu bar into the application-level menu bar area. 

## Parameters

MenuBarstring containing the name of a menu bar, or a field (or indirect reference to a field), a variable, or a function that evaluates to the string. 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
<0  |  An error occurred. $procerror contains the exact error.   
0  |  Option trigger of the selected menu item is empty  
>0  |  Value returned by the Option trigger of the selected menu item  
  
Table 2. Values commonly returned by $procerror following pulldown Value  |  Error constant  |  Meaning   
---|---|---  
-1125  |  <UPROCERR_MENU> |  The specified menu does not exist.   
  
## Use

pulldown without the /load switch can only be used in character mode. 

## Description

A Uniface application possesses two default menu bar areas which are defined declaratively: 

  * Application menu bardeclared in the Initial Menu Bar field of the Define Startup Shell form. 

  * Form menu bardefined in the Menu Bar field of the Define Form Windows Properties form. 

Using the /load switch . changes the menu bar loaded by the Initial Menu Bar declaration. The menu bar that is loaded depends on the current value of $variation

![Caution icon](../images/caution_icon.jpg)Caution:

Avoid using the pulldown/load statement in the Pulldown triggers; the effect of this can be very disconcerting. 

## Using pulldown in Character Mode

When using pulldown without the /load switch, note the following:

  * Use pulldown only when the TRIG parameter is present on the $MENU_BAR assignment setting. This indicates that Uniface should handle Pulldown triggers and menu bars as it did prior to V5.2. For more information, see [$MENU_BAR](MENU_BAR.md "Assign the position, video attributes, and behavior of menu bars."). 

  * Use pulldown only in the application-level and form-level Pulldown triggers. 

The pulldown statement (without the /load switch) activates the current application-level menu bar; that is, it positions the cursor on the first option of the application menu bar and allows the user to select options using either the cursor keys or the mnemonic letter. 

If the MenuBar argument is present, the menu specified is loaded and then activated. (This is equivalent to a pulldown/load MenuBar statement followed by a pulldown statement.) The menu bar that is loaded depends on the current value of $variation. 

## Changing the form-level menu bar

You cannot change the form-level menu bar using a pulldown or pulldown/load statement. If you need to use different form-level menu bars for a form in different situations, define the menu bar in several different libraries. Then set $variation to the appropriate library _before_ the form is run. 

## Example: Loading a Menu 

The following example loads the menu P_USYS, but does not activate it, that is, the focus is not changed: 

     ; trigger: Execute
    
    pulldown/load "P_USYS"
    edit NAME_FIELD

## Example: Activating a Menu in Character Mode

The following example activates a menu: 

     ; trigger: Pulldown
    
    pulldown

This example only works if $MENU_BAR has been set to TRIG in the assignment file. It is better to do this declaratively, rather than use the Pulldown triggers. 

**Related Information**  

[$MENU_BAR](MENU_BAR.md "Assign the position, video attributes, and behavior of menu bars.")