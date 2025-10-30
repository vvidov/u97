[📋 Table of Contents](../toc.md)

---

# $selectlist

Return or set the select list for an entity. 

$selectlist(Entity) {= SelectList} 

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

  * SelectListindexed list that contains field names to be included. 

## Return Values

Indexed list of all field names in the select list of Entity. 

If an error occurs, $procerror contains a negative value that identifies the exact error.

Table 1. Values of $procerror commonly returned after $selectlistValue  |  Error constant  |  Meaning   
---|---|---  
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1102  |  <UPROCERR_ENTITY> |  An incorrect entity name was provided; either the entity name is not valid syntactically or the entity is not available in the component.   
  
## Use

Allowed in entity service components.

## Description

If $selectlist is used within an expression, it returns the select list of Entity as an indexed list of unqualified field names. 

When you set a select list, Uniface automatically includes key fields in the select list whether or not they are included in SelectList. However, if the entity related to the foreign key is not painted on the component, it is excluded from the select list. Non-database fields included in the SelectList are ignored. For more information on select lists, see _Lists of items_. 

## Example: Setting and Displaying a Select List 

The following example sets the select list of the entity, PERSON, and displays the list in a message: 

    $selectlist (PERSON) = "NAME;ADDRESS"
    if ($procerror = 0)
       retrieve
       putmess "The following fields have been retrieved:"
       putmess $selectlist
    else
       message/error "Name and/or address cannot be retrieved."
    endif

**Related Information**  

Lists and Sublists

List Handling in Proc