[📋 Table of Contents](../toc.md)

---

# $empty

Check whether an entity or a named area frame is empty. 

$empty{(Entity | Frame)} 

## Parameters

  * Entityname of the entity to be queried. If omitted, the current entity is used. 

  * Framename of a named area frame. If omitted, the current named area frame is used. 

## Return Values

Table 1. Values Returned by $empty Value  |  Meaning   
---|---  
2  |  The entity or frame contains only the empty default occurrence; in forms and reports, the property Suppress Print if Empty is true.   
1  |  The entity or frame contains only the empty default occurrence.  
0  |  The entity or frame contains at least one occurrence with data in it.   
""  |  The entity or frame does not exist.   
  
## Use

Allowed in forms, reports, and dynamic and static server pages, (and in service, session service, and entity service components that are not self-contained). 

## Description

The function $empty allows you to determine whether the named area frame or entity specified by entity or frame is empty. 

An entity or named are frame is considered to be empty if it contains only the default empty occurrence and no data has been entered. If the default occurrence contains declarative initial values, it is still considered empty. However, an occurrence that was created with creocc is considered to be a user occurrence that contains data. 

You can use the $empty function to determine whether to print a break frame when there is no data in _Frame_. This is often preferable to printing an empty entity or area frame. It makes most sense to test whether an entity has occurrences associated with it before you attempt to print it. For example, in the Occurrence Gets Focus trigger of an outer entity, you can test whether any (or all) inner entities have occurrences associated with them. 

## Example: Printing Break Frames Based on $empty 

The following example prints the break frame NO_INVOICES if there are no occurrences of the inner entity INVOICES: 

     ; trigger: Occurrence Gets Focus
    ; entity: CUSTOMERS (the outer entity)
    
    if ($empty(INVOICES) = 2)
       printbreak "NO_INVOICES"
    endif

**Related Information**  

print

printbreak

Printing from Uniface