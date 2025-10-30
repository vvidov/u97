[📋 Table of Contents](../toc.md)

---

# public

Modifier for an operation, handle, or scope definition that indicates it is available for external use.

In operation statement:

{public} operation OperationName

In params block:

{public} handle ParameterName : Direction

In variables block:

{public} handle VariableName

Prior to scope block:

{public} web

## Use

Can be used in operation, params, and variables blocks, and with the web keyword prior to a scope block. public handle can be selected when defining fields, global variables, and component variables.

## Description

For operations, using the public modifier makes it available in the component signature so that it can be invoked by other components. For scope definitions, it is used with the web keyword to indicate that an operation, Detail trigger, or OnChange extended trigger can be directly invoked from the client browser.

    public operation getAccounts
    ...
    end

**Related Information**  

[Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.")

Public and Partner Operations

[Input and Output Scope](InputAndOutputScoping.md "Uniface provides a data scoping mechanism to control the data that is included in the execution of DSP triggers and operations, whether they are executed on the client or on the server. All data is blocked until the result of the trigger or operation is processed by the browser. While blocked, the data cannot be modified by the enduser \(there is no point because it will be overwritten anyway\). Any trigger or operation requests in the queue that use the same data are put on hold until the data is unblocked again.")