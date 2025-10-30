[📋 Table of Contents](../toc.md)

---

# getShortName

Returns the unqualified name of the current object. 

Object.getShortName()

## Arguments

None

## Return Value

Returns the unqualified name of the current object.

For example, if the current object is a uniface.Entity object, the unqualified name is in the form ENTITY. 

If the current object is a uniface.Instance object, the name is the same as the fully-qualified name returned by getName.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

**Available On**  

uniface.Instance

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")