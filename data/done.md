[📋 Table of Contents](../toc.md)

---

# done

Exit from the Proc module without changing $status. 

done

## Return Values

The done statement does not affect $status. 

## Use

Allowed in all Uniface component types.

## Description

The statement done immediately exits from the Proc module. If you want to return a value, use the return statement rather than done. 

The following example shows how to use the done statement: 

    ; trigger: Quit
    
    if ($formmod = 0)
       done
    else
       message "Data modified!! Use STORE before QUIT."
       return (-1)
    endif

**Related Information**  

[break](break.md "Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, .")

end

exit

return