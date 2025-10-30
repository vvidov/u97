[📋 Table of Contents](../toc.md)

---

# Assignments

In Proc, the equal sign (=) assigns the result of an expression to a local variable, component variable, global variable, field, or status function.

The general format of a Proc assignment is: 

Variable = Expression

Field = Expression

@Field = Expression

$Function = Expression

where:

  * Variablespecifies the literal name of a local varaible, component variable or global variable

  * Fieldspecifies the literal name of a field to which Expression is assigned

  * @Fieldspecifies the literal name of a field that holds the name of the field to which Expression is assigned

  * $Functionspecifies the literal name of a status function to which Expression is assigned

  * Expressionspecifies the expression that is assigned

## Example: Assignments in Proc

The following Proc example shows a basic assignment:

    myVar = "My expression"

The following Proc example shows an assignment in combination with a Proc function:

    $1 = $lowercase("My expression")

The following Proc example shows an assignment to an indirected field:

    FIELD1 = ""
    FIELDNAME = "FIELD1"
    @FIELDNAME = $lowercase("My expression")
    ; Result: FIELD1 contains "my expression"

**Related Information**  

=