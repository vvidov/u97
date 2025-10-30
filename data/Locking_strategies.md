[📋 Table of Contents](../toc.md)

---

# Locking Strategies

Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined. 

Uniface recognizes the following types of locking: 

  * Optimistic Locking

  * [Cautious Locking](Cautious_locking.md "Cautious locking causes an occurrence to be locked at the time that a user makes the first modification to a database field in the entity, or when an erase statement is issued in a valid context. \(For erase to be valid, the data must come from the database.\) Cautious locking is the default Uniface locking method.")

  * Paranoid Locking

The type of locking applied depends on the defaults for your DBMS, the definition of the entity or entities in the application model, and the use of the /lock switch with the read instruction. 

If an entity contains one or more variable-length fields, Uniface creates an overflow table or file. Occurrences in overflow tables or files are not usually locked. 

## How Uniface Causes Locking

If possible, Uniface makes the DBMS lock separate rows. In some circumstances, pages are locked. If this is not possible, Uniface forces the DBMS to lock an occurrence by comparing the occurrence in the component with the occurrence in the database and, if the occurrences are the same, by forcing a lock with a dummy write to the database. Comparing occurrences and attempting a dummy write to the database can be costly in performance in some cases. Uniface offers a more advanced way of handling this with the U_VERSION field. 

## Releasing Locks

Generally, a commit or rollback causes locks to be released. The end of a transaction in a DBMS which recognizes transactions also causes any outstanding locks to be released.

**Subtopics**

  * Optimistic Locking  
Optimistic locking postpones locking the occurrence until the modified data is actually stored. This causes the lock to be applied at the last possible moment, which can result in considerable performance improvements in multiuser environments, especially for On-line Transaction Processing (OLTP). 
  * [Cautious Locking](Cautious_locking.md)  
Cautious locking causes an occurrence to be locked at the time that a user makes the first modification to a database field in the entity, or when an erase statement is issued in a valid context. (For erase to be valid, the data must come from the database.) Cautious locking is the default Uniface locking method.
  * Paranoid Locking  
Paranoid locking causes the occurrence to be locked as soon as it is read. This is achieved with the read/lock statement. 
  * [U_VERSION for Improving Locking Performance](Improving_locking_performance_with_U_VERSION.md)  
Uniface supports a version mechanism which can improve performance by using a field called U_VERSION. U_VERSION is a one-byte field which you must assign to an entity for it to work. In other words, it is not automatically available. 
  * Maximum Number of Locked Entities  
The maximum number of files or tables which can be open at one time depends on the number of I/O channels the DBMS connector requires and the setting for $MAXFILES in an assignment file. Under almost all circumstances, you do not need to be concerned with this restriction because Uniface ensures that files are closed and opened as necessary. However, because a locked file cannot be closed, this maximum does determine how many files can be locked at the same time. 
  * [Locking Behavior With an Entity Service](Locking_behavior_with_an_entity_service.md)  
When a component entity access the database via and entity service, the data is locked by the entity service. The entity service has the same locking behavior as a normal database entity, except when cautious locking is used. In this case the ulock operation in the entity service is activated by the lock statement of a component.