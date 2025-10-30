[📋 Table of Contents](../toc.md)

---

# getProperties

Returns the properties of this Uniface data object.

Return=Object.getProperties()

## Arguments

None

## Return Value

Returna JavaScript object with each attribute representing a field or occurrence property. For example, in JavaScript Object Notation (JSON), such an object is represented as: 

     {
       "style:color"   : "red",
       "html:title"    : "incorrect value"
    }          

## Exceptions

The following exception may be thrown: uniface.InvalidDataObjectException

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

uniface.Occurrence

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

[clearProperties](jsUniface_clearProperties.md "Restores the initial widget properties of the Uniface data object.")

getProperty

setProperties