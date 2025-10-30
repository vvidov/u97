[📋 Table of Contents](../toc.md)

---

# getProperty 

Returns the value of a property of this Uniface data object.

Return = Object.getProperty(PropertyName)

## Arguments

PropertyNamename of the field or occurrence property.

## Return Value

Returnvalue of the named property, or undefined if this object does not have such a property

## Exceptions

The following exception may be thrown: uniface.InvalidDataObjectException

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

uniface.Occurrence

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

[clearProperty](jsUniface_clearProperty.md "Restores the initial value of the specified property.")

[getProperties](jsUniface_getProperties.md "Returns the properties of this Uniface data object.")

setProperty