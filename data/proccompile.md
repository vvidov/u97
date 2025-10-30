[📋 Table of Contents](../toc.md)

---

# proccompile

Compile a piece of Proc at run time. 

proccompile /expression | /condition ProcToBeCompiled {, ContextList}

## Switches

  * /expressioncompiles the Proc as an expression. 

  * /conditioncompiles the Proc as a condition. 

## Parameters

  * ProcToBeCompiledProc to be compiled. 

  * ContextListlist containing sublists with references to objects, such as fields and variables, used in ProcToBeCompiled.

## Return Values

$result returns the compiled Proc module created by proccompile, which can also be executed with $expression or $condition.

The values in $status following proccompile are:

Table 1. Values returned in $statusValue | Meaning  
---|---  
< | An error occurred. $procerror contains the exact error.  $abs($status) contains the position in the Proc string where the compiler error occurred  
0 | Proc compiled successfully   
  
## Use

Allowed in all Uniface component types.

## Description

The proccompile statement compiles a piece of Proc code at run time so it can be checked before it is used in an $expression or $condition Proc function. 

Unknown references in ContextList result in compile errors, which will be returned in $procerror. Every sublist is identified by one of the following context identifiers, specifying the object type: 

  * ITEMSlist of items allowed 

  * FIELDSlist of fields allowed 

  * VARIABLESlist of Parameters or Variables allowed 

  * COMPONENTVARIABLESlist of component variables allowed 

  * GLOBALVARIABLESlist of global variables allowed 

## Example: Compiling Proc at Runtime

The following example demonstrates the use of proccompile, $condition, and $expression. proccompile is used to check the entered business rules in the DO_DISCOUNT and DISCOUNT fields, $condition is used to evaluate DO_DISCOUNT, and $expression is used to return the result of DISCOUNT.

The field DO_DISCOUNT contains the condition for a discount and DISCOUNT contains the actual expression for the discount. At run time, values can be entered for both fields that will determine whether a discount should be given, and the actual amount of the discount. 

For example, the following line should be entered in the field DO_DISCOUNT if a discount should be given when more then 100 articles are ordered (where the field AMOUNT contains the number of ordered articles):

    AMOUNT>100

And the following line should be entered in the field DISCOUNT if the actual discount is 10 percent of the total cost of the articles (where the field PRICE contains the unit price of the ordered article): 

    0.1*AMOUNT*PRICE

The following Proc code checks the entered business rules and executes them accordingly:

    entry total_cost
    variables
       numeric vDiscount
    endvariables
    ; This Proc entry calculates total cost of ordered article including discount
    ; Check syntax of discount condition in field DO_DISCOUNT
    
    proccompile/condition DO_DISCOUNT, "FIELDS=AMOUNT"
    if ($procerror < 0)
       message/error "Incorrect syntax for discount condition (%%$procerror)"
       putmess $procerrorcontext
       return -1
    endif
    
    ; Check discount condition
    if ($condition($result)) ; Use compiled Proc in $result
    ; A discount should be given
    ; Check syntax of discount expression in field DISCOUNT
       proccompile/expression DISCOUNT, "FIELDS=AMOUNT!;PRICE"
       if ($procerror < 0)
          message/error "Incorrect syntax for discount expression (%%$procerror)"
          putmess $procerrorcontext
          return -1
       endif
    
    ; Execute discount
    ; Use compiled Proc in $result
       vDiscount = $expression($result)
    
    ; Or, use uncompiled expression
    ; vDiscount = $expression(DISCOUNT)
    else
    ; No discount should be given
    ; Set discount to 0
       vDiscount = 0
    endif
    COST = AMOUNT * PRICE - vDiscount
    return 0
    end

**Related Information**  

[$abs](abs.md "Return the absolute value of X \(|X|\).")

[$condition](condition.md "Return the result of evaluating a conditional expression.")

[$expression](expression.md "Return the result of evaluating a nonconditional expression.")

[$result](result.md "Return the result of certain Proc statements and tree widget events.")