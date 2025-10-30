[📋 Table of Contents](../toc.md)

---

# User-Defined Functions

In Uniface, it is possible to create user-defined functions that can be used in the Proc language just as any other function. 

To define your own function, define an entry with a return type. On the first line after entry, use the returns statement to define the return type. For example:

    entry MULTIPLY
    returns numeric
    
    params
       numeric PAR1: IN
       numeric PAR2: IN
    endparams
    
    variables
       numeric MultiplyResult
    endvariables
    
    MultiplyResult = PAR1 * PAR2
    return MultiplyResult
    end

You call a user-defined function just as you would any other function. For example:

    $1 = MULTIPLY(2, 4)
    ; $1 equals 8

You can create user-defined functions anywhere you can define a Proc module. Any Proc entry defined with the entry statement can have a returns statement (which makes it a function), irrespective of where the Proc entry resides. This includes all triggers at model and component-level, in local Proc modules triggers, and in global Proc modules in Libraries. 

In a global Proc module, you can create user-defined functions without an entry statement. In this case, the function is given the name of the global Proc module. 

Operations cannot have a return type and cannot be used as functions.