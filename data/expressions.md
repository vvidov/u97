[📋 Table of Contents](../toc.md)

---

# Expressions

An expression is a Proc statement that, after execution, resolves to a value. An expression cannot be executed by itself; it is always used as part of an assignment, condition, or argument, or in a string substitution.

In Uniface, every expression has a string representation. As a consequence, an expression can always be assigned to or substituted in a string. Uniface performs implicit data type conversion if the expression is of a data type other then String.

![Caution icon](../images/caution_icon.jpg)Caution:

When testing conditions, you should not rely on implicit type conversion to use strings as if they were Booleans. You should always explicitly state what you are testing for. For example, use if (var1 = "true"), not if (var1).

## Example: Expressions in Conditions, Assignments, and Arguments

The following Proc examples show how expressions can be used: 

  * In an assignment:
        
        myVar = "My expression"

  * In a condition:
        
        if (myVar = "My expression") var1 = var2
        
        if ($1 = "My expression") $2 = $1

  * As an argument of a Proc Statement:
        
        putmess "My expression"

  * As an argument of a Proc Function:
        
        $1 = $lowercase("My expression")

  * Proc Function $time used as an expression in an assignment:
        
        $1 = $time

  * Proc Function $time used as an expression in string substitution:
        
        putmess "The current time is %%$time%%%"

**Related Information**  

$expression

Operators