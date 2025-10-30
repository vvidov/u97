[📋 Table of Contents](../toc.md)

---

# Exec

Defines the component behavior when the component is activated.

For all components except DSPs:

   ;trigger Execute

   {paramsBlock}

   {variablesBlock}

   Your code here ...

For DSPs only:

   ;trigger Execute 

   {public web}

   {scopeBlock}

   {variablesBlock}

   Your code here ...

## Return Values

The value in $status is available after the activate statement that started the component. 

## Use

All components.

## Description

The Exec operation is the default operation that is executed when a component is activated by the activate Proc statement. 

The Exec operation is implemented in the Execute trigger of the component. For more information, see the Execute trigger.

**Related Information**  

[Execute](Execute.md "Location for implementing the Exec operation, which is the default operation for the activate statement.")