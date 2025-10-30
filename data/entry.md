[📋 Table of Contents](../toc.md)

---

# entry

Label the start of a Proc entry

entry EntryName

_... Proc statements and precompiler directives_

end

## Parameters

EntryNameliteral name of the entry; can have a maximum length of 32 bytes; these characters can be letters (A-Z), digits (0-9), or underscores (_). 

## Return Values

The entry statement does not affect the value of $status. 

## Use

Allowed in form, service and report components

Declared in triggers of startup shells, components, and component entities and fields and global Proc.

## Description

The entry statement defines the name and the starting point for a Proc module that is referenced by a call statement. It acts as an implicit end for the previous module or operation. An entry statement must be in the same component or global Proc as the call statement that references it. 

If parameters are defined for the entry, the params block should be the first statement following the entry statement. If local variables are defined for the module, the variables block should follow the params block, if that is present. 

## Entries in Field Triggers

Proc modules that are defined in the Local Proc Modules triggers for all fields belonging to that entity are always available, regardless of whether that field has been drawn on the component. However, Proc modules that are defined in other triggers of a field are available only if that field has been drawn or included in the field list for the entity. 

## Entries in Subtype Triggers

If two subtypes of an entity contain entry statements with the same EntryName, when they are drawn on a single component, a compilation error results because of the multiple occurrences of the same EntryName. To avoid this problem, you can create a global Proc named EntryName and remove the entry modules from the subtypes. 

## Entries in Global Procs

Be careful when using entry in a global Proc. Place any statements not in the subroutine at the beginning of the global Proc. If you call a global Proc which contains one or more entry statements, as well as one or more statements which are not physically part of any module labeled with the entry statement, the Proc interpreter ignores these 'loose' statements unless they are the first statements in the global Proc. 

In the following example, the Store trigger contains a call to an entry defined in the Local Proc Modules trigger of the component

    ; trigger: <Store>
    call LSTORE

    ; trigger: Local Proc Modules (component-level)
    entry LSTORE
       store
       if ($status < 0)
          message "Store error!"
          rollback
       else
          message "Store done."
          commit
       endif
    end

**Related Information**  

[call](call.md "Execute the specified entry or global Proc.")

params

variables