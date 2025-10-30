[📋 Table of Contents](../toc.md)

---

# getDSPInstance

Returns a reference to the uniface.Instance object that contains the current object. _Deprecated._

![Important icon](../images/caution_icon.jpg)Important: The function getDSPInstance is deprecated. Use getInstance instead. For more information, see getInstance.

Object.getDSPInstance()

## Arguments

None

## Return Value

Returns a reference to the uniface.Instance object.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

Using the this keyword to get the current object, use getInstance to get the parent component instance and activate an operation.

     this.getInstance().activate("myoperation"); 

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")