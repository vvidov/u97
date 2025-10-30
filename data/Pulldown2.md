[📋 Table of Contents](../toc.md)

---

# Pulldown (Component)

Location for handling the processing that should occur after the structure editor function ^PULLDOWN is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| PULS  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the application-level Pulldown trigger may be activated.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

Pulldown triggers are activated _only_ when the assignment file setting for $MENU_BAR includes the parameter TRIG. If this is the case, the component-level Pulldown trigger is activated by the structure editor function ^PULLDOWN. 

## Description

![Caution icon](../images/caution_icon.jpg)Caution:

It is strongly recommended that you do not use Pulldown triggers; they are provided for compatibility with pre-V5.2 applications. 

The menu bar for a form is declared in the Menu Bar option of the Define Component Properties form. It cannot be changed in Proc code by a pulldown or pulldown/load statement. You should not use pulldown/load in the Pulldown trigger. 

Any Proc code in the component-level Pulldown trigger overrides the application-level Pulldown trigger. It is not possible to activate the application-level trigger if the component-level trigger contains Proc code. 

**Related Information**  

[$MENU_BAR](MENU_BAR.md "Assign the position, video attributes, and behavior of menu bars.")