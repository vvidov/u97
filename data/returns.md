[📋 Table of Contents](../toc.md)

---

# returns

Define the returned data type of a Proc module. 

returns DataType

## Parameters

DataTypeany Uniface datatypes. 

## Return Values

The returns statement does not affect $status. 

## Use

Allowed in all Uniface component types.

## Description

The returns Proc statement defines the returned data type of a Proc module. It should be placed before the Params block. 

The following code is an example of how to code for the Proc statement returns: 

    entry MULTIPLY
    returns numeric
    params
       numeric PAR1 : IN
       numeric PAR2 : IN
    endparams
    
    variables
       numeric MULTIPLYRESULT
    endvariables
    
    MULTIPLYRESULT = PAR1 * PAR2
    return MULTIPLYRESULT
    end ; MULTIPLY

**Related Information**  

[entry](entry.md "Label the start of a Proc entry")

[operation](operation.md "Define an operation that will be executed on the server.")