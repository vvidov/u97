[📋 Table of Contents](../toc.md)

---

# Leave Modified Occurrence

Entity (only in form components, not in the Web environment) 

Characteristic | Description  
---|---  
Trigger abbreviation| LMO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than zero, the user cannot leave the occurrence; the terminal will not beep. (Remember that a negative value during a ^STORE immediately terminates the ^STORE function.)   
  
## Trigger Activation

The Leave Modified Occurrence trigger is activated (after the Validate Occurrence trigger) when the user repositions the cursor to another occurrence (either of the same entity or of another entity) after modifying the original occurrence. This cursor movement can result from structure editor functions such as ^NEXT_OCC, ^STORE, ^ACCEPT (but not ^QUIT), or ^CURSOR_DOWN. 

The Leave Modified Occurrence trigger is not activated in the following situations: 

  * If the only modifications were made by Proc statements. 

  * If the cursor returns to the occurrence and leaves again, and the user does not remodify the data during the new visit. 

## Description

This trigger is the main location for all occurrence-level calculations, for example, updating a running total. 

## Using $occcheck

It is possible to force this trigger to be activated using the Proc statement set $occcheck. If you place Proc code in the Leave Modified Occurrence trigger, it is wise, at least during application development, to use set $occcheck in each Proc module that modifies fields in this entity. This ensures that the code you supply in the Leave Modified Occurrence trigger is always activated whenever the data in the occurrence is modified. 

The following example prevents the user from leaving the modified occurrence if the field SALARY is greater than 100000 and the field JOB is not PRESIDENT: 

    ; trigger: Leave Modified Occurrence
    if ((SALARY > 100000) & (JOB != "PRESIDENT"))
    message "See me at once! -- The Boss"
    return -1
    endif

**Related Information**  

Validate Occurrence