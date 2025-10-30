[📋 Table of Contents](../toc.md)

---

# $instancedb

Return an indication whether data in the current instance has been retrieved from a database. 

$instancedb{(InstName)} 

## Parameters

InstNamecomponent instance name; optional; can be a literal name, string, variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current instance (started with newinstance or activate) is used. 

## Return Values

Table 1. Values returned in $instancedb Value  |  Meaning   
---|---  
""  | 

  * InstName omitted and there is no current instance, for example, in the Application Execute trigger. 
  * InstName omitted and current instance is a form started with run. 
  * No instance named InstName can be found in the component pool. 
  * InstName is not correct; that is, the field or variable is not found or the string is not a valid instance name (see newinstance). 

0  | 

  * No entities have been retrieved from a database, for example, the user has not retrieved data, only entered it 
  * $instancedb has been reset to 0 by a Proc statement 
  * No entities are painted on the component 

>0  |  An entity in the instance has been retrieved from a database  
  
## Use

Allowed in all types of components. 

## Description

The $instancedb function is used to test whether _any_ occurrence in InstName has been retrieved from a database. The $instancedb function is evaluated as an inclusive OR of all the entity-level flags indicating database origin. 

The following statements affect the value of $instancedb: 

Table 2. Statements that change $instancedb (or $formdb) Statement  |  Action  |  Discussion   
---|---|---  
clear |  Sets $instancedb to 0  |    
clear/e |  Sets $instancedb to 0  |  If the only entities retrieved are related to the cleared entity.   
No change  |  If the only entities retrieved are _not_ related to the cleared entity.   
erase |  Sets $instancedb to 0  |    
erase/e |  Sets $instancedb to 0  |  If the only entities retrieved are related to the erased entity.   
No change  |  If the only entities retrieved are _not_ related to the erased entity.   
release |  Sets $instancedb to 0  |    
release/e |  Sets $instancedb to 0  |  If the only entities retrieved are related to the released entity.   
No change  |  If the only entities retrieved are _not_ related to the released entity.   
release/mod |  Sets $instancedb to 0  |    
release/e/mod |  Sets $instancedb to 0  |  If the only entities retrieved are related to the released entity.   
No change  |  If the only entities retrieved are _not_ related to the released entity.   
retrieve |  Sets $instancedb to 1  |  ^RETRIEVE causes the first outermost entity to be retrieved with its related entities. Any unrelated entities are not automatically retrieved. Internally, the entity-level flags for database origin are set. This affects the value that $instancedb becomes when any unrelated entities use Proc statements that modify $instancedb.   
retrieve/e |  Sets $instancedb to 1  |  The specified entity is retrieved with its related entities. Any unrelated entities are not automatically retrieved. Internally, the entity-level flags for database origin are set. This affects the value $instancedb becomes when any unrelated entities use Proc statements that modify $instancedb.   
store |  Sets $instancedb to 1  |    
store/e |  Sets $instancedb to 1  |  Internally, the entity-level flags for database origin are set for the entity and related entities stored. This affects the value $instancedb becomes when any unrelated entities use Proc statements that reset $instancedb.   
  
For more information, see Effects of Proc Statements on Instance-Level Proc Functions.

When an entity that is painted as an up (or foreign) entity has empty Write Up and Delete Up triggers, for the purposes of $instancedb, that entity is _not_ considered to be a DBMS entity. Even if data for the up entity has been retrieved as a result of a retrieve/e, the value of $instancedb is not affected. 

## Example: Using $instancedb to Determine the Behavior of ^CLEAR

The following example shows how to use $instancedb to determine the behavior of the ^CLEAR function: 

     ; trigger: Clear
    if ( $instancedb > 0 & $componenttype = "F")
       release
       message "Controls released; data available as default for new input"
    else
       clear
    endif

In the example, the first time the ^CLEAR function is used, the Proc code releases the controls on primary key fields and marks retrieved data as being entered by the user. The second time that ^CLEAR is used, the data is removed from the instance (but _not_ the database). 

**Related Information**  

newinstance

[$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.")

$instancemod

Clear