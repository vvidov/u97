[📋 Table of Contents](../toc.md)

---

# $callup

For the current trigger, call the same trigger one level up in the call-up hierarchy. If the trigger is not defined one level up, then the next available level up is called (if applicable).

$callup

Example: return $callup

## Return Values

Table 1. Values returned in $status Value  |  Meaning   
---|---  
NumericValue  |  The return value from the trigger that was executed one level up.  
  
## Use

This function is only allowed in triggers that can call up to the same trigger on the parent object, at a higher level: 

  * Detail trigger of Field
  * Help trigger of Field
  * Menu trigger of Field, Entity, or Component 
  * Asynchronous Interrupt trigger of Component
  * Pulldown trigger of Component

It is not allowed at the most generic level of these triggers, thus not in: 

  * Detail trigger of Entity
  * Help trigger of Entity
  * Menu trigger of Application Shell
  * Asynchronous Interrupt trigger of Application Shell
  * Pulldown trigger of Application Shell

## Description

Use the $callup function to call the same trigger one level up in the call-up hierarchy, or the next available level up, if applicable.

Figure 1. Call-up Hierarchy  
![Callup hierarchy for triggers that support the $callup function](../images/bubblingHierarchy.png)

Upon return from a $callup call, the value of $status is whatever it was at the moment the called-up trigger returned.

## Example: Using $callup

The following example shows how the $callup function can be used to call the entity-level Detail trigger from a field-level Detail trigger:

    ; Detail trigger of field FLD.ENT.MDL
      variables
        string vStatus
      endvariables
      putmess "This is the field-level detail trigger"
      vStatus = $callup
      putmess "vStatus is %%(vStatus), $status = %%($status)"
    end
    
    ;----------------------------------------------------
    ; Detail trigger of entity ENT.MDL
      putmess "This is the entity-level detail trigger"
      $status = 321
      return 123
    end 

When the Detail trigger of FLD.ENT is activated, the message frame will contain this output:

    This is the field-level detail trigger
    This is the entity-level detail trigger
    vStatus is 123, $status = 321

Version |  Change  
---|---  
9.7.03 G302  
10.2.01 F102 |  Introduced