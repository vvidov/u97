[📋 Table of Contents](../toc.md)

---

# Order of Fields in an Entity

The order of fields in an entity influences performance because of a Uniface feature called _field subsetting_ , in which Uniface groups the fields in an occurrence into subsets of adjacent fields and then either formats these as groups or not.

Field subsetting is part of the formatting process applied to the contents of the fields that are displayed in a component or referenced in Proc coding. Uniface creates subsets so that four or more adjacent fields that are not used (and therefore need no formatting) are grouped together and not formatted. As a general rule, the most frequently used fields should form contiguous groups within a row. 

Another reason for ordering fields within a row only applies to non-relational databases, such as flat file systems. For those databases, each row is read until the field or fields needed are found, so the most frequently used fields should be placed at the beginning of a row. The field U_VERSION plays a particular role in this context. If defined, Uniface uses U_VERSION for all three locking strategies to check if an occurrence in the database has changed, instead of going through all the individual fields of a row. U_VERSION should therefore be placed directly behind the primary key fields in a row. 

In summary, the suggested order of fields is: 

  1. Primary key fields (contiguous) 

  2. U_VERSION (if used) 

  3. Foreign key fields 

  4. Candidate keys 

  5. Indexed fields 

  6. Most commonly used fixed length fields 

  7. Least commonly used fixed length fields 

  8. Variable length fields 

For example, entity A combines two entities (B and C) with a many-to-many relationship. Entity B most often serves as entry point of an access path. In this case, the foreign key that implements the relationship to entity B should be placed before the foreign key to entity C.

**Related Information**  

U_VERSION for Improving Locking Performance