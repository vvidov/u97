[📋 Table of Contents](../toc.md)

---

# Delete Up

Location for handling delete of occurrences in up entities; if an entity is painted as an up entity, removing occurrences from the database is only possible if the Delete Up trigger contains a delete statement. 

Characteristic | Description  
---|---  
Trigger abbreviation| DLUP  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Delete Up trigger is activated during the processing of the Proc statements erase and store for each database occurrence of an up entity that will be removed. 

## Description

This trigger is only activated for up entities, that is, for up relationships. (If an entity is painted as a down entity, the Delete trigger is activated instead; see that trigger for more information.) 

When storing data after removing occurrences, the store statement causes Uniface to activate the Delete Up trigger for every foreign entity present in the component in which one or more occurrences has been removed. 

The Delete Up trigger for an inner, up entity is also activated when an occurrence of the outer entity is removed, and the store statement is used. The exact details of the processing that takes place in this situation is in the description of $occdel. 

By default, the Delete Up trigger is empty. 

If the Delete Up trigger of an up entity contains Proc code, the Lock trigger of this entity is activated when the user modifies an occurrence in the up entity. If the Delete Up trigger is empty, the Lock trigger of the up entity is not activated. 

The Delete up trigger is not fired if referential integrity is handled by the database, rather than by Uniface. For more information on how referential integrity is handled, see the connector documentation for your database.

## Beware!

![Caution icon](../images/caution_icon.jpg)Caution:

Placing a delete statement in the Delete Up trigger can have serious implications for database integrity. 

This is not advisable unless you can be absolutely sure that there are no outer entities that use this occurrence of the up entity, and that the information in this occurrence can be safely deleted. 

Using delete in this trigger for an up entity can cause serious problems in the store process. DBMSs that cannot handle referential integrity constraints (that is, Uniface does it for them) could delete an up occurrence while related, orphan occurrences still exist. Uniface does not carry out the constraint check in this case, because of your code. 

DBMSs which do support referential integrity constraints return store errors if they detect constraint violations which are tolerated by Uniface. This is especially likely to happen if compiling the component returns a warning message indicating that an entity needed for integrity control has not been painted. 

**Related Information**  

[Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.")

Store

Write Up