[📋 Table of Contents](../toc.md)

---

# while

Define a while/endwhile loop. 

while ( Condition)

   ... one or more Proc statements ... 

endwhile

## Parameters

Conditionexpression that evaluates to a Boolean. Uniface converts any data types specified in the expression to boolean data types (For more information, see [Implicit Type Conversion](Implicit_type_conversion.md "Uniface implicitly converts the data type whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types.") and [Operators](Operators.md "Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.").). 

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The while statement loops through all the following Proc statements (up to the associated endwhile) as long as Condition is evaluated as TRUE (that is, nonzero). The endwhile statement causes an implicit goto to the associated while statement. When Condition is FALSE (that is, 0), Uniface continues with the statements (if any) following the associated endwhile. 

It is advisable to indent all statements between the while and corresponding endwhile. 

If only one Proc statement is required for the while block, that statement can appear on the same line as the while instruction; in this case, do not include an endwhile. (You are advised not to use one-line while statements, since they make Proc code difficult to read and maintain.) 

Use the break statement to terminate a while loop early. 

Conditional statements such as if/endif, while/endwhile, and repeat/until can be nested up to 32 levels. 

The following example shows the use of the while statement: 

    ; this code selects the occurence of F2.E1
    ; that matches NAMEDUMMY
    
    if (F2.E1 != NAMEDUMMY)
       $CURR_OCC$ = $curocc
       $NAME$ = NAMEDUMMY
       $COUNTER$ = 1
       setocc "E1", $COUNTER$
       while ((F2.E1 != $NAME$) & ($status >= 0))
          $COUNTER$ = ($COUNTER$ + 1)
          setocc "E1", $COUNTER$
       endwhile
       if ($status < 0)
          message "%%$NAME$ is not available."
          setocc "E1", $CURR_OCC$
          return (-1)
       endif
    endif
    $prompt = F2.E1

**Related Information**  

[break](break.md "Unconditionally exit a loop initiated by for, forentity, forlist, repeat, or while, .")

[selectcase](selectcase.md "Define a block of conditional case selections.")

[Conditions](conditions.md "A condition is a logical expression that evaluates to a boolean value. It is typically used in conditional processing initiated by Proc statements such as if, repeat, selectcase, and while.")

[Operators](Operators.md "Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.")

[Implicit Type Conversion](Implicit_type_conversion.md "Uniface implicitly converts the data type whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types.")