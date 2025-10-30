[📋 Table of Contents](../toc.md)

---

# getField 

Get the named field in the specified occurrence. 

Return =Occurrence.getField(FieldName)

## Arguments

FieldNamename of the required field

## Return Value

Returnuniface.Field object representing the named field, or null if there is no such field contained by the current object.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Description

Returns the uniface.Field object that represents the specified field in this occurrence.

**Available On**  

uniface.Occurrence

**Related Information**  

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")