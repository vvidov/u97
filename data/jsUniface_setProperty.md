[📋 Table of Contents](../toc.md)

---

# setProperty 

Sets the specified widget property to a given value.

Return = Object.setProperty(PropertyName, Value)

## Arguments

PropertyNamename of the widget property.

## Return Value

Returnnew value for the specified widget property.

## Exceptions

The following exception may be thrown: [uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.")

## Description

The initial values of the widget properties can be set declaratively only for Fields. For Fields, Entities and Occurrences, they can be set procedurally in Proc using the following commands: 

  * For entities: $entityproperties and $curentproperties
  * For occurrences: $occproperties
  * For fields: $properties and $fieldproperties

Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using the setProperty and setProperties API functions.

You can use the clearProperties function to reset all the widget properties of the object to their initial values.

## Example: Using setProperty

In the following example, setProperty is used to set the HTML property display to none, thereby hiding the field.

     ; Detail trigger for field HIDE
    webtrigger
     scope
     endscope
     javascript
       this.getParent().getField("MYFIELD").setProperty("style:display", "none");
     endjavascript
    end

**Available On**  

[uniface.Entity](jsUniface_Entity.md "The uniface.Entity object provides access to selected properties of the component entity that it represents. It is returned by the getEntities and getEntity functions of the uniface.Instance and uniface.Occurrence objects.")

[uniface.Occurrence](jsUniface_Occurrence.md "The uniface.Occurrence object provides access to selected properties of the occurrence that it represents. It is returned by the getOccurrence function of the uniface.Entity object.")

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

[clearProperty](jsUniface_clearProperty.md "Restores the initial value of the specified property.")

[getProperty](jsUniface_getProperty.md "Returns the value of a property of this Uniface data object.")

[setProperties](jsUniface_setProperties.md "Sets widget properties for a Uniface data object in JavaScript.")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")