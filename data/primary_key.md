[📋 Table of Contents](../toc.md)

---

# primary key

A field or group of fields designated as the unique identifier of each occurrence of an entity.

After an occurrence has been stored you should not change the primary key. Although some DBMSs support this action, in many other DBMSs this can lead to a referential integrity violation or corrupt data.

**Related Information**  

[candidate key](candidate_key.md "Any field or combination of fields that uniquely identifies an occurrence of an entity.")

[foreign key](foreign_key.md "A field, or combination of fields, in a many entity that matches the primary key or candidate key of a one entity.")