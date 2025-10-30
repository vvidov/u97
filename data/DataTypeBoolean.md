[📋 Table of Contents](../toc.md)

---

# boolean

Uniface data type specifying a Boolean value of T or F.

boolean ParameterName : Direction

boolean VariableName

## Use

Use in params and variables blocks to define the data type of a parameter or variable. The data type can be selected when defining fields, global variables, and component variables.

## Description

The Boolean data type is interpreted as either TRUE or FALSE. An empty value, and the values 0, F, f, N, and n are interpreted as FALSE. All other values are interpreted as TRUE. 

    params
       boolean pCreditApproved : INOUT
    endparams

**Related Information**  

Data Types

Data Handling in Proc

Packing Codes for Boolean Data