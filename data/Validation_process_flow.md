[📋 Table of Contents](../toc.md)

---

# Validation Process Flow 

For Uniface forms that are run interactively, events that change focus are the events that start implicit validation. Uniface does not activate the Leave triggers in components that have no user interaction, such as hidden forms and Uniface services and server pages. 

## Data Processing in Forms Running Interactively

For Uniface forms that are run interactively, events that change focus are the events that start implicit validation. Uniface first checks declarative validation constraints, then activates the Validate triggers, followed by their respective Leave triggers: 

  * Validate Field->Leave Field 

  * Validate Key->Leave Modified Key 

  * Validate Occurrence->Leave Modified Occurrence 

For example, when the user moves the cursor from a key field KeyField to a non-key field and the key is complete, the trigger activation sequence is as follows: 

  1. Validate Field (KeyField) 

  2. Leave Field (KeyField) 

  3. Validate Key 

  4. Leave Modified Key 

Any event that changes the focus, such as going to another field with the ^NEXT_FIELD structure editor function, starts the validation process. (The structure editor functions ^ACCEPT and ^STORE leave the active path and consequently carry out all outstanding data validation on the active path just left.) 

Use the Validate triggers to define business rules that cannot be specified declaratively. Use the Leave triggers to handle user interface issues. 

The Leave Field trigger deals with the presentation logic, while the Validate Field trigger deals with business logic. 

    ;trigger: Leave Field
    if ($fieldendmod)
       if (CUSTCODE = Special)
         $prompt = SPECIAL_DISCOUNT ;next field
         $fieldsyntax (DISCOUNT) =  "DIM" ;make inaccessible
       else
         $fieldsyntax (DISCOUNT) =  "" ;make accessible
       endif
    endif
    return
    
    ;trigger: Validate Field
    if (DISCOUNT >= 0 & DISCOUNT <= 100))
       return(0)
    else
       return(-1)
    endif
    done

## Data Processing in Components Without a User Interface

Uniface does not activate the Leave triggers in components that have no user interaction, such as hidden forms and Uniface services and server pages. Validation rules are encoded in the Validate triggers, which fire regardless of the user interface. You can explicitly start validation by issuing the relevant Proc statement. Uniface implicitly starts validation when the store statement is issued.