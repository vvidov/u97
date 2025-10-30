[📋 Table of Contents](../toc.md)

---

# clearProperties

Restores the initial widget properties of the Uniface data object.

Object.clearProperties()

## Arguments

None

## Exceptions

The following exception may be thrown: uniface.InvalidDataObjectException

## Description

The initial values of the widget properties can be set declaratively only for Fields. For Fields, Entities and Occurrences, they can be set procedurally in Proc using the following commands: 

  * For entities: $entityproperties and $curentproperties
  * For occurrences: $occproperties
  * For fields: $properties and $fieldproperties

Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using the setProperty and setProperties API functions.

You can use the clearProperties function to reset all the widget properties of the object to their initial values.

## Example: Restoring Properties

A common use of this function would be to replace a field's current set of properties with a new set of properties.

     vField.clearProperties();
    vField.setProperties({"style:color": "red", "html:title":"incorrect value"})

**Available On**  

uniface.Entity

uniface.Occurrence

uniface.Field

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

clearProperty

getProperties

setProperties