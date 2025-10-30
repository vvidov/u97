[📋 Table of Contents](../toc.md)

---

# restricted delete

In a one-to-many relationship, a delete constraint that determines that an occurrence of the one entity cannot be deleted if there are related occurrences of the many entity.

**Related Information**  

[one-to-many relationship](onetomany_relationship.md "A relationship between two entities \(for example, X and Y\), where more than one occurrence of Y can exist for each occurrence of X, and only one occurrence of X exists for all related occurrences of Y.")

[delete constraint](delete_constraint.md "The rule in a one-to-many relationship governing how Uniface behaves when an occurrence of the one entity is deleted and there are related occurrences of the many entity.")

[cascade delete](cascade_delete.md "A type of delete constraint in a one-to-many relationship that determines that a delete operation on the one entity automatically deletes each occurrence of the many entity that has a matching foreign key.")

[nullify delete](nullify_delete.md "In a one-to-many relationship, a delete constraint that determines that a delete operation on an occurrence of the one entity automatically sets all instances of a foreign key to NULL in related occurrences of the many entity.")