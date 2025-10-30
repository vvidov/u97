[📋 Table of Contents](../toc.md)

---

# $subsetreturn

Return only the most recently retrieved occurrences of an entity to its operation entity parameter. 

$subsetreturn(Entity)

$subsetreturn(Entity) = Expression

set | reset $subsetreturn(Entity)

## Parameters

Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

$subsetreturn returns the most recently retrieved occurrences of an entity to its operation entity parameter. 

Table 1. Values returned in $subsetreturn Value  |  Meaning   
---|---  
0  | $subsetreturn is not enabled.   
>0  | $subsetreturn is currently enabled.   
  
If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $subsetreturnValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1113  |  <UPROCERR_PARAMETER> |  Parameter name not valid or not defined.   
  
## Use

Allowed in an operation with an entity parameter, Entity, whose direction is OUT or INOUT. This operation can be in a form, service, or report component 

## Description

An entity parameter usually contains all occurrences of that entity. However, $subsetreturn provides the entity parameter, Entity, with only the most recently retrieved occurrences of Entity. This is especially useful for, but not limited to, retrieving via retrieve/a. Occurrences that are removed from the hitlist, or deleted from the database are not returned. 

## Example: Return a Hitlist Using $subsetreturn

In this example $subsetreturn is used to return a hitlist that includes all customers from the USA: 

    operation GET_USA_CUSTOMERS
    params
       entity CUSTOMER : OUT
    endparams
    
    creocc "CUSTOMER", 0
    retrieve/a "CUSTOMER"
    set $subsetreturn
    
    end ; GET_USA_CUSTOMERS

**Related Information**  

retrieve/a

set

reset