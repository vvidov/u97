[📋 Table of Contents](../toc.md)

---

# getFields 

Returns an array of uniface.Field objects contained by the current object.

Return =OccurrenceObject.getFields()

## Arguments

None

## Return Value

Returnan array of uniface.Field objects that represent the entities that are direct children of the occurrence object. The array is sorted alphabetically by field name.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

**Available On**  

uniface.Occurrence

**Related Information**  

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")