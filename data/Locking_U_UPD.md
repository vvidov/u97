[📋 Table of Contents](../toc.md)

---

# Locking

Locking strategy to use when saving data for this entity

Attribute | Value  
---|---  
Physical Property Name| U_UPD  
Property Type| string  
Value | Representation | Description  
---|---|---  
Y| Cautious|  An occurrence is locked when a user makes the first modification to a database field in the entity, or when an occurrence is included.   
O| Optimistic|  An occurrence is not locked until the modified data is stored. This means that the lock is applied at the last possible moment.   
N| No Updates|  All write, delete, and lock Proc statements are ignored. The user can modify data in the form, but the changes are not saved. Use this option to prevent updates for one or more entities in a form, while leaving the remaining entities unrestricted.   
  
## Description

You can also use paranoid locking to lock an occurrence at the moment it is read, using the read/lock Proc statement.

![Note icon](../images/note_icon.gif)Note:  Your choice of locking has important consequences for the performance and usability of the application at run time, particularly if you change the setting from Cautious to Optimistic, or the other way around. It is recommended that you leave the application model default in place. 

**Related Information**  

read

[Locking Strategies](Locking_strategies.md "Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined.")