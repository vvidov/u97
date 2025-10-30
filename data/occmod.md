[📋 Table of Contents](../toc.md)

---

# $occmod

Return the modification status of an occurrence. 

$occmod{(Entity)} 

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned by $occmod Value  |  Meaning   
---|---  
1  | 

  * Occurrence has been removed
  * At least one field has been modified. The field can be any database field or a non-database field (if Entity is a non-database entity). 

0  | Occurrence has not been removed and no field has been modified.   
""  | Entity does not exist or is not painted on the component.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

$occmod is an occurrence-level function that tests the modification status of data in the current occurrence of the specified entity. 

The $occmod function is set to 0 by the following events and statements: 

  * Restarting a component (except when the component has the Keep Data in Memory property set). 

  * retrieve (Note that $occmod can be set to 1 _before_ a retrieve has been performed.) 

  * store

  * release

  * clear

  * reload

Events that cause a field to be modified (and $occmod set to 1) include: 

  * The user enters a retrieve profile in an empty field. 

  * The user changes the value of data that has been retrieved. 

  * A non-database field is modified by a Proc assignment (=) without the /init switch. 

In this example, $occmod checks whether the current occurrence of ENTNAME has been modified, and records this status in the message frame. 

     $13 = $occmod (ENTNAME)
    selectcase $13
       case 0
          putmess "The occurrence is unmodified"
       case 1
          putmess "The occurrence has been modified"
    endselectcase

**Related Information**  

[$formmod](formmod.md "Return the modification status of data in the current form.")

[$occcheck](occcheck.md "Return or set the requirement for checking an occurrence.")

[$occdbmod](occdbmod.md "Return the modification status of a database occurrence.")