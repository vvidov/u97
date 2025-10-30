[📋 Table of Contents](../toc.md)

---

# goto

Branch unconditionally to the specified label. 

goto Label

## Parameters

Labellabel of a statement in the current Proc module

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The goto statement continues execution within the current Proc module, beginning at the statement identified by Label. For a more structured approach to programming, use the while or repeat statements. 

## Example: goto Proc Label

The following example deletes the first 1001 records, then exits the current component. This is typically used when a component is defined for transaction processing. 

    ; trigger: Execute
    
    $1 = 0
    retrieve
    
    start:          ; the label ends with a colon (:)
    if ($1 = 1001)
       store
       exit
    else
       remocc
       $1 = $1 + 1
    endif
    goto start      ; but no colon is used in the goto line

**Related Information**  

[break](break.md "Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, .")

[done](done.md "Exit from the Proc module without changing $status.")