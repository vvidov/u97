[📋 Table of Contents](../toc.md)

---

# =

Assigns the value of an expression to a field, variable, or function. 

{compute} Target{/init} = Expression

## Switches and Clauses

  * computecomputes the value of Expression and assigns it to Target. In practice, the statement is usually omitted, leaving only the assignment operator

  * /initsets the value of the target field _in a non-database occurrence_ without changing the status of $fieldmod, $occmod, $occdbmod, $formmod, $formdbmod, $instancemod, or $instancedbmod. 

The /init switch is useful when you are assigning a retrieve profile for an empty entity or initializing values in a new occurrence. 

This switch has no effect once a retrieve has been completed. 

## Parameters

  * Targetname of a field, variable, or function. (Not all functions can serve as the target of an assignment; see the information about individual functions in _Proc functions_.) 

  * Expressionexpression made up of operators and parentheses (()) used to combine elements of the Proc language, that is, constants, fields, variables, and functions. 

## Return Values

The = statement does not affect $status. 

## Use

Allowed in all Uniface component types.

## Description

The compute instruction itself is optional and is usually used for legibility.

In an assignment statement, reading from left to right, the first equals sign (=) is the assignment operator. If more than one equals sign occurs, the rest are interpreted as relational operators. For example, in the following figure, the Boolean result of the expression x="A" is assigned to $1: 

Figure 1. The left-most equals sign (=) is the assignment operator  
![Graphical content.](../images/fig13_1.jpg)

![Note icon](../images/note_icon.gif)Note: In self-contained services and reports, global variables and some Proc functions cannot be used in the expression, or as the target of the assignment. 

The value of Expression is implicitly converted to the data type associated with Target. For more information, see Implicit Type Conversion. .

## Compound Operators

Compound operators combine the assignment operator (=) with an arithmetic operator. They provide a shorthand notation when performing an arithmetic calculation on the value of a field or variable and assigning the result to the same field or variable. For example:

  * A += 1 is equal to A = A + 1

  * A -= 1 is equal to A = A - 1

  * A *= 2 is equal to A = A * 2 

  * A /= 3 is equal to A = A / 3

  * A %= 10 is equal to A = A % 10

## Example: =

The following example shows the use of the compute statement: 

     ; trigger: Leave Field
    TOTPRICE = (QUANTITY * PRICE)
    $1 = CUSTNAME
    $2 = "price modified"

## Example: Setting a Retrieve Profile Using /init 

The following example uses the /init switch to set a retrieve profile in the Execute trigger of a component. 

     ; trigger: Execute
    GENDER/init = "M"
    JOB/init = "RETIRED"
    retrieve

**Related Information**  

Implicit Type Conversion

[$fieldmod](fieldmod.md "Return the modification status of a field.")

[$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

[$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.")

[$occmod](occmod.md "Return the modification status of an occurrence.")