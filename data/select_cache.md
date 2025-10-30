[📋 Table of Contents](../toc.md)

---

# select cache

The hitlist when it contains complete occurrences, instead of only the primary key or physical record address of the occurrences.

Uniface generates a select cache when the sum total of all data in an occurrence that would normally exist in abbreviated primary key or physical record address format in the hitlist is less than a certain size; this size is dependent on the system and Uniface version being used, and is usually around half a kilobyte per occurrence.

**Related Information**  

[hitlist](hitlist.md "A temporary list of the primary key or physical record address of every occurrence of an entity in a database that matches a retrieve profile \(each occurrence is one hit\), but which has not yet been fetched from the database.")

[primary key](primary_key.md "A field or group of fields designated as the unique identifier of each occurrence of an entity.")