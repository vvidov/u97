[📋 Table of Contents](../toc.md)

---

# isEqualTo

Indicates whether the current API object equals another API object, meaning that they both represent the same Uniface object.

Object.isEqualTo(ObjectName)

## Arguments

ObjectNameAPI object with which to compare the current object

## Return Value

Returns true if the current object equals the specified object; otherwise, false

## Exceptions

The following exceptions may be thrown:

[uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.") if the current object is not valid 

**Available On**  

[uniface.Instance](jsUniface_Instance.md "The uniface.Instance object provides access to selected properties and methods of the component instance that it represents.")

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")