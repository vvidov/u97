[📋 Table of Contents](../toc.md)

---

# partner

Modifier for an operation, handle, or web definition that indicates it is unavailable for external use. 

In operation statement:

{partner} operation OperationName

In params block:

{partner} handle ParameterName: Direction

In variables block:

{partner} handle VariableName

In web statement:

{partner} web

## Use

Can be used in operation, params, and variables blocks, and in web instructions preceding a scope block. 

partner handle can also be selected when defining fields, global variables, and component variables.

## Description

For operations and handles, using the partner modifier makes it available only for use inside the component itself. 

For scope definitions, it is used with the web keyword to indicate that an operation, Detail trigger, or OnChange extended trigger cannot be directly invoked from the client browser.

**Related Information**  

[Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.")

Public and Partner Operations