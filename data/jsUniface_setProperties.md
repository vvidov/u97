[📋 Table of Contents](../toc.md)

---

# setProperties

Sets widget properties for a Uniface data object in JavaScript.

Object.setProperties(Properties)

## Arguments

Propertiesa JavaScript object with property name-value pairs

## Exceptions

The following exception may be thrown: [uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.")

## Description

The given object may specify widget properties that the Entity, Occurrence, or Field already has, in which case the property value is overwritten with the new value, or properties that the object does not yet have, in which case the object gets that additional property.

In JavaScript Object Notation (JSON), such an object is represented as:

     {
       "style:color"   : "red",
       "html:title"    : "incorrect value"
    }          

The initial values of the widget properties can be set declaratively only for Fields. For Fields, Entities and Occurrences, they can be set procedurally in Proc using the following commands: 

  * For entities: $entityproperties and $curentproperties
  * For occurrences: $occproperties
  * For fields: $properties and $fieldproperties

Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using the setProperty and setProperties API functions.

You can use the clearProperties function to reset all the widget properties of the object to their initial values.

## Example: Setting Properties

The following example sets the color and title properties of a widget:

     vField.setProperties({"style:color":"red", "html:title":"incorrect value"})          

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

[uniface.Occurrence](jsUniface_Occurrence.md "The uniface.Occurrence object provides access to selected properties of the occurrence that it represents. It is returned by the getOccurrence function of the uniface.Entity object.")

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

[clearProperties](jsUniface_clearProperties.md "Restores the initial widget properties of the Uniface data object.")

[getProperties](jsUniface_getProperties.md "Returns the properties of this Uniface data object.")

setProperty

[$properties](properties.md "Return or set the current widget properties of a field.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")