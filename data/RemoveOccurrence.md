[📋 Table of Contents](../toc.md)

---

# Remove Occurrence

Location for handling the processing that should occur after the structure editor function ^REM_OCC is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| RMO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, the occurrence is marked for deletion when data in the component is stored.   
Return values|  If $status is less than zero, the terminal beeps and the occurrence is not marked for deletion.   
  
## Trigger Activation

The <Remove Occurrence> trigger is activated by the structure editor function ^REM_OCC. 

## Description

This trigger is used to define the processing that should occur when the user tries to remove an occurrence. It can be used to verify that removing this occurrence is a valid action. 

The data is not actually deleted from the database by ^REM_OCC. This occurs only when the data is stored. At that point, the Delete trigger is activated for each removed occurrence (instead of the Write trigger). 

The status of the occurrence (removed or not removed) can be checked in the Delete trigger with the $occdel function. 

You may want users to confirm that they actually want to remove the occurrence. This can be quite tiresome for users after a while, so it can be a good idea to create an expertise-based system, in which a global variable defines a user's abilities, such as novice or experienced. This is shown in the following Proc code: 

    ; trigger: Remove Occurrence
    if ($$USER_CLASS = "Novice") ;novice user, prompt for confirmation
    askmess "Mark this occurrence for removal (y/n) ? "
    if ($status = 0) ;No
    return -1 ;do not remoove
    else ;Yes
    return 0 ;mark for removal
    endif
    else ;experienced user, trust em
    return 0
    endif

**Related Information**  

[remocc](remocc.md "Mark an occurrence of the specified entity for deletion at the next store.")

[Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.")