[📋 Table of Contents](../toc.md)

---

# Type

Type of key

Attribute | Value  
---|---  
|   
Property Type| choice  
Dynamic?| N  
Default value| Primary  
Value | Representation | Description  
---|---|---  
P| Primary|  The primary key is the field, or combination of fields, that uniquely identifies each occurrence of the entity. Each entity has only one primary key, which must be the first key defined. If there is no field that can uniquely identify each occurrence of the entity, use a collection of fields as the compound primary key. An index is automatically created for the primary key.   
I| Index|  An index key consists of one or more fields in an entity. By defining an index key, you request the DBMS to maintain a sorted list for that key. This can improve performance when searching for the required occurrences in a database. It can decrease performance when occurrences are created or removed. Index keys are not necessarily unique.   
C| Candidate|  Like the primary key, a candidate key is a field or combination of fields that uniquely identifies each occurrence of the entity. (A primary key is therefore also a candidate key.)  An entity can have more than one candidate key when there is more than one field that uniquely identifies each occurrence of the entity.  By definition, the combination of all the fields in an entity can also be a candidate key because each occurrence of an entity must be unique. You can use a candidate key as the foreign key when defining a relationship. However, use the primary key if possible. This is recommended because Uniface does not perform the default data integrity checks when a relationship is defined using a candidate key.  Uniface automatically creates indexes on candidate keys.   
  
## Description

The first key that you define must be the primary key.

The [$keytype](keytype.md "Return the type of the specified key.") function can be used to get a key's type in Proc