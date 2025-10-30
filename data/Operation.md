[📋 Table of Contents](../toc.md)

---

# operation

Define an operation that will be executed on the server.

{public | partner } operation OperationName | PredefinedOperationName

{public web | partner web }

{ScopeBlock}

{ParamsBlock}

{VariablesBlock}

YourProcCode

{end}

## Arguments

  * publicincludes the operation in the component signature so that it can be invoked by from an external component by an activate statement; default

  * partnerexcludes the operation from the signature; it can only be invoked from within the component itself.

  * OperationNameliteral name of the operation; maximum length of 32 bytes. The characters can be letters (A-Z), digits (0-9), and underscores (_), and must begin with a letter (A-Z). 

  * PredefinedOperationNameone of the following predefined operations, which define component behavior in specific circumstances: 

    * Initexecuted when a component instance is created with newinstance or activate. 

    * Cleanupexecuted when a component is removed

    * Attachexecuted when a contained DSP is attached to a parent DSP

    * Detachexecuted when an attached child DSP is detached from its parent.

  * publicwebdetermines whether the operation can be called from a web browser when used in DSPs. 

  * ScopeBlockspecifies the data to be included in a DSP request-response exchange. See scope.

  * ParamsBlockdefines the operation's parameters. See params.

  * VariablesBlockdefines the local variables used by the operation. See variables.

## Return Values

The operation declaration itself does not return a value. However, you can use the return statement to have the operation return a value in $status. 

## Use

Allowed in all Uniface component types.

## Description

The operation block defines an operation that can be called by an activate statement. It acts as an implicit end for the previous operation or Proc module. It can be used only in the Operations trigger. 

By default, an operation is public, meaning that it can be activated by other components. If you want it to be accessible only within the component, you must declare it as partner.

If you define scope, parameters, or variables for the operation, they should be declared in that orderfirst the scope block, followed by the params block, and then the variables. 

## Operation Names

When specifying the operation name:

  * Do not enclose the name in double quotation marks ("). 

  * Do not use the names Exec, Accept, and Quit. (These are predefined operations that are implemented in the triggers Execute, Accept, and Quit, respectively). 

  * Do not define operations named ABORT or COMPLETE, because these are reserved for future use. 

## Operations on the Web

When operation is used in a DSP:

  * Use the public web statement if you want the operation to be activated from a DSP, or the partner web statement if the operation is to be referenced by scope definitions of triggers or other operations that are themselves declared as public or partner web.

  * Use a scope definition to define the data that will be included in the request-response exchange between the client and the server. If omitted, the scope is assumed to be both input and output, meaning that all data in the DSP will be included in both the request and the response.

Activating operations from the browser initiates a request-response cycle, since operations can only be executed on the server. To execute an operation on the browser, it must be defined with the weboperation command.

If an operation is defined with the same name as the weboperation, the last one defined is the one that is used.

## Example: Defining an Operation

The following example shows the operation DISCOUNT, defined in the Operations trigger of a service component named SERV1: 

     ; Operations trigger of service SERV1
    operation DISCOUNT
    params
       string CUSTID : IN
       numeric AMOUNT : INOUT
       numeric PERCENTAGE : OUT
    endparams
    ; no discount till proven otherwise
    ; 20% discount for Uniface
    ; 15% discount for Acme
    ; adjust amount
    PERCENTAGE = 0
    if ( CUSTID == "ufbv" ) PERCENTAGE = 20
    if ( CUSTID == "acme" ) PERCENTAGE = 15
    AMOUNT = AMOUNT * ( 100 - PERCENTAGE) / 100
    end

The operation DISCOUNT could be referenced from another component as follows: 

     activate "SERV1".DISCOUNT (ID.CUST, TOTAL.INVOICE, $DISCOUNT$)

## Example: Calling an Operation Recursively 

The following example shows the operation FACTORIAL, defined in the Operations trigger of a service component named CALCULATOR: 

     operation FACTORIAL
    params
       numeric N : IN
       numeric F : OUT
    endparams
    variables
          numeric W
    endvariables
    
    if ( N > 1 )
       W = N - 1
       activate "calculator".FACTORIAL (W, F)
       F = N * F
    else
       if ( N = 1 )
          F = 1
       else
          F = 0
       endif
    endif
    
    end ; operation FACTORIAL

**Proc**  

return

weboperation

**Predefined Operations**  

[Init](init.md "Defines the component behavior when a component instance is created with newinstance \(or by activate when newinstance is executed implicitly\).")

[Cleanup](cleanup.md "Defines the component behavior when a component instance is removed.")

[Attach](attach_1.md "Defines the component behavior for a contained DSP instance after it is attached to a parent DSP.")

[Detach](detach.md "Defines the component behavior when a contained DSP component instance is detached from the parent DSP.")

**Related Information**  

[Operations](Operations.md "Location for defining component operations.")

Public and Partner Operations