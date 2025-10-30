[📋 Table of Contents](../toc.md)

---

# clearProperty 

Restores the initial value of the specified property. 

Object.clearProperty (PropertyName)

## Arguments

PropertyNamename of the property to remove.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Description

The initial values of the widget properties can be set declaratively only for Fields. For Fields, Entities and Occurrences, they can be set procedurally in Proc using the following commands: 

  * For entities: $entityproperties and $curentproperties
  * For occurrences: $occproperties
  * For fields: $properties and $fieldproperties

Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using the setProperty and setProperties API functions.

You can use the clearProperties function to reset all the widget properties of the object to their initial values.

**Available On**  

uniface.Entity

uniface.Occurrence

uniface.Field

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

[clearProperties](jsUniface_clearProperties.md "Restores the initial widget properties of the Uniface data object.")

getProperty

setProperty