[📋 Table of Contents](../toc.md)

---

# $formdb

Return a value that indicates whether data in the current form has been retrieved from a database. 

$formdb

## Return Values

Table 1. Values returned in $formdb Value  |  Meaning   
---|---  
0  | In the following cases: 

  * No entities have been retrieved from a database 
  * $formdb has been reset to 0 by a Proc statement 
  * No entities are painted on the form 

1  | An entity in the form has been retrieved from a database   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The $formdb function is used to test whether _any_ occurrence in the form (started with run) or form instance (started with newinstance or activate) has been retrieved from a database. 

Statements that affect the value of $formdb are the same as those that affect $instancedb: 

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
  
(You could consider $formdb to be an inclusive OR of all the entity-level flags indicating database origin.) 

## Example: Specifying the Behavior of the ^Clear Function 

The following example shows how to use $formdb to determine the behavior of the ^CLEAR function: 

    ; trigger: Clear
    
    if ($formdb > 0)
       release
       message "Controls released; data available as default for new input"
    else
       clear
    endif

In the example, the first time the ^CLEAR function is used, the Proc code releases the controls on primary key fields and marks retrieved data as being entered by the user. The second time that ^CLEAR is used, the data is removed from the form (but _not_ from the database). 

**Related Information**  

[$formdbmod](formdbmod.md "Return the modification status of database fields in the current form.")

$formmod

$instancedb

$instancedbmod

$instancemod