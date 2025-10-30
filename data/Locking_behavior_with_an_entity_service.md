[📋 Table of Contents](../toc.md)

---

# Locking Behavior With an Entity Service 

When a component entity access the database via and entity service, the data is locked by the entity service. The entity service has the same locking behavior as a normal database entity, except when cautious locking is used. In this case the ulock operation in the entity service is activated by the lock statement of a component.

Optimistic locking for entity services works in the same way as for other components. Paranoid locking is run by using the /lock switch of the read statement in the entity service. 

For cautions locking, the ulock operation in the entity service is activated by the lock statement of a component if cautious locking is used. All fields of the occurrence are locked because the ulock operation usually contains the lock statement. 

Figure 1. Locking Through an Entity Service  
![Locking via entity service](../images/lockinginentityservice.png)

When a lock is requested:

![Callout number 1](../images/zzCallout1.png)|  The Lock trigger in the component is activated.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  The Lock trigger contains a lock statement, which activates the entity service's ulock operation.  
![Callout number 3](../images/zzCallout3.png)|  The entity service locks causes the DBMS connector to lock the row in the database  

**Related Information**  

Optimistic Locking

[Cautious Locking](Cautious_locking.md "Cautious locking causes an occurrence to be locked at the time that a user makes the first modification to a database field in the entity, or when an erase statement is issued in a valid context. \(For erase to be valid, the data must come from the database.\) Cautious locking is the default Uniface locking method.")

Paranoid Locking