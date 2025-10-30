[📋 Table of Contents](../toc.md)

---

# getType

Returns a constant string denoting the object type. 

Object.getType()

## Arguments

None

## Return Value

Returns one of:

  * uniface.TYPE_DSPINSTANCE for uniface.Instance objects

  * uniface.TYPE_ENTITY for [uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.") objects

  * uniface.TYPE_OCCURRENCE for uniface.Occurrence objects

  * uniface.TYPE_FIELD for [uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.") objects

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

**Available On**  

uniface.Instance

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")