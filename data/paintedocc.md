[📋 Table of Contents](../toc.md)

---

# $paintedocc

Return the number of occurrences painted for the specified entity. 

$paintedocc{(Entity)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $paintedocc Value  |  Meaning   
---|---  
""  | Entity does not exist or is not painted on the component   
>0  | Number of occurrences painted for the specified entity.   
  
## Use

Allowed in form and report components (and in service components that are not self-contained). 

This example shows a form on which occurrences of entity CUSTOMER have been painted in three rows and two columns. In this case, $paintedocc(CUSTOMER) returns 6, the total number of occurrences. 

Figure 1. Multiple Occurrences Painted on a Form  
![Multiple occurrences painted on a form](../images/fig14_2.jpg)

**Related Information**  

print

$printing