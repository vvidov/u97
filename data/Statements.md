[📋 Table of Contents](../toc.md)

---

# Statements

A statement causes Uniface to execute the specified action. Statements can be used to, for example, activate a component, perform database I/O, or call another Proc module.

The general format of a Proc statement is: 

Statement{/Switch1 /Switchn} {Parameter1,Parametern} 

where:

  * Statementspecifies the literal name of a Uniface Proc Statement

  * Switchspecifies the literal name of a switch, specific for Statement. Switches control the way Proc statements behave.

  * Argumentspecifies an expression of which the result is passed as argument to Statement

Examples of Proc statements are: 

     activate "DOCUMENT_LIST"
    edit/nowander
    retrieve/e "DOCUMENT"
    store
    scan $string$, "search me"

For more information, see [Proc: Statements](Proc_statements_IS.md "The Uniface Proc language consists of a series of Proc statements that cause Uniface to perform specified actions, such as running a form, retrieving data, locking an occurrence, calling another Proc module, and so on.").

## Return Values

Proc statements do not directly return a value; instead they set the following functions: 

  * $procerrorexecution result of the statement (for Uniface statements only). $procerror contains zero, if execution of the statement succeeded, and a negative value if it failed. The exact meaning of the value in $procerror varies per statement.

  * $statusexecution result for all statements.

For Uniface statements, $status contains zero or a positive value, if execution of the statement succeeded, and a negative value, if it failed. The exact meaning of the value in $status varies per statement.

For user defined Proc modules (called with either activate or call), $status contains the value as returned by the Proc module.

  * $resultresult of the statement.

A number of Uniface statements, such as scan, uppercase, and filebox, put the result of the statement in $result. The exact meaning of the value in $result varies per statement.

**Related Information**  

[$procerror](procerror.md "Return the reason for an error in Proc execution.")

[$status](status.md "Return or set the current condition code.")

[$result](result.md "Return the result of certain Proc statements and tree widget events.")