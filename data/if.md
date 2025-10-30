[📋 Table of Contents](../toc.md)

---

# if

Define an if/endif conditional block. 

if Condition 1 )

        ... one or more Proc statements ... 

{elseif Condition 2 )

        ... one or more Proc statements ... 

... 

elseif Condition n )

        ... one or more Proc statements ... } 

{else

        ... one or more Proc statements ... } 

endif

## Clauses

  * ifdefines a condition and marks the Proc code to be executed if the condition is met.

  * elseifdefines an alternative condition to that introduced by the If statement, and marks the Proc code to be executed if the Condition is met.

  * elsemarks the Proc code to be executed if none of the previous conditions have been met. If no else clause is present, no Proc statements are executed. 

  * endifmarks the end of the if conditional block

## Parameters

Conditionexpression that evaluates to a Boolean. Uniface performs implicit data type conversion if the expression is of a data type other then Boolean.

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

An if/endif block allows you to write Proc code that is conditionally executed based on the results of logical expressions. Each Condition is evaluated in sequence, beginning with the one on the if statement. 

  * If a Condition is evaluated as TRUE, the following group of Proc statements up to the next elseif, else, or endif statement is executed. 

  * If a Condition is FALSE, the Proc statements following the else statement are executed. If no else clause is present, no Proc statements are executed. 

## Nesting and Writing if Blocks

Any number of elseif clauses may be included. Conditional statements such as if/endif, while/endwhile, and repeat/until can be nested up to 32 levels. 

  * In each if, elseif, and else clause, if there is more than one Proc statement, each statement must begin on a separate line, beginning on the line below the if, elseif, or else statement. 

  * If only one Proc statement is required for the if clause, it can occur on the same line as the if; in this case, do not include any elseif clauses, an else clause, or an endif. 

  * If only one Proc statement is required for an elseif clause, it can occur on the same line; in this case, do not include further elseif clauses, an else clause or an endif. 

  * If only one Proc statement is required for the else clause, it can occur on the same line; in this case, do not include an endif. This style of programming is not recommended. 

## Example: Conditionally Printing a Break Frame

The following example shows how an if statement is used to conditionally print a break frame: 

    ; trigger: Leave Printed Occurrence
    ; if next invoice date different
    ;    print "SUBTOTAL" break frame
    ;    set subtotal to 0
    ;    start printing on next page
    ; else
    ;    print next line empty
    
    AMOUNT.SUBTOTAL = (AMOUNT.SUBTOTAL + INVAMOUNT)
    if (INVDATE != $next(INVDATE))
       printbreak "SUBTOTAL"
       AMOUNT.SUBTOTAL = 0
       eject
    else
       skip
    endif

This could also be written as: 

    ; trigger: Leave Printed Occurrence
    ; if next invoice date different
    ;    print "SUBTOTAL" break frame
    ;    set subtotal to 0
    ;    start printing on next page
    ; else print next line empty
    
    AMOUNT.SUBTOTAL = (AMOUNT.SUBTOTAL + INVAMOUNT)
    if (INVDATE != $next(INVDATE))
       print_break "SUBTOTAL"
       AMOUNT.SUBTOTAL = 0
       eject
    else skip

The first format is more legible than the second. For ease of maintenance, it is recommended that you use only the first format. 

## Example: Determining the Alphabetic Range of a Field

The following example illustrates a simple use of the elseif clause to determine the alphabetic range of the field NAME: 

    $1 = NAME[1:1]
    if ($1 < "M")
       message "NAME starts A-L"
    elseif ($1 > "M")
       message "NAME starts N-Z"
    else
       message "NAME starts M"
    endif

**Related Information**  

[Conditions](conditions.md "A condition is a logical expression that evaluates to a boolean value. It is typically used in conditional processing initiated by Proc statements such as if, repeat, selectcase, and while.")

Operators

Implicit Type Conversion

while

repeat

selectcase