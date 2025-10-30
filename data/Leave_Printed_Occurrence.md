[📋 Table of Contents](../toc.md)

---

# Leave Printed Occurrence

Location for handling the processing that should occur after an occurrence is printed. 

Characteristic | Description  
---|---  
Trigger abbreviation| LPO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Leave Printed Occurrence trigger is activated after an occurrence has been printed and before the next occurrence becomes active. 

## Description

You can use this trigger when writing a report for such things as: 

  * Accumulating values, such as totals, subtotals, and so on. 

  * Calculating or copying fields into break frames. 

  * Testing whether a break frame should be printed. 

![Note icon](../images/note_icon.gif)Note: It is only possible to place Proc code in this trigger in the Component Editor, not when defining the entity in the application model. The Leave Printed Occurrence trigger does not form part of an entity's model definition, because it is always specific to the presentation component in which the entity is placed. 

    ; trigger: Leave Printed Occurrence
    ; entity : INVOICE
    if (INVDATE != $next(INVDATE))
       $CUSTNAME$ = NAME.CUSTOMER
       eject
    endif