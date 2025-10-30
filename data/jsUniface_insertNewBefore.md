[📋 Table of Contents](../toc.md)

---

# insertNewBefore

Inserts a new occurrence before this occurrence.

Return =Object.insertNewBefore()

## Arguments

None

## Return Value

Returnnewly created uniface.Occurrence object.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException if this occurrence is not valid

  * uniface.OccurrenceCreationException if the entity has non-editable fields

## Description

Creates a new occurrence and inserts it right before this one in the list of the Entity's occurrences.

**Available On**  

uniface.Occurrence

**Related Information**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")