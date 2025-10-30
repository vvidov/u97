[📋 Table of Contents](../toc.md)

---

# setValrepArray

Set the ValRep for a field in the current occurrence using an array. This ensures that the specified order of value-representation pairs is kept.

FieldObject.setValrepArray(ValRepArray)

## Arguments

ValRepArraynew ValRep for the field instance, represented as an array. For example, in JavaScript Object Notation (JSON), such an array is represented as: 

     [
      ["1", "paperback"],
      ["2", "hardcover"],
      ["3", "e-book"]
    ]

## Exceptions

The following exceptions may be thrown:

  * [uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.")

## Description

The initial values of a DSP field's ValRep list can be set in the widget properties dialog, or they can be set in Proc using $fieldvalrep. 

The setValrep and setValRepArray functions set the ValRep list for the specified field _in the current occurrence_. Only this single instance of the specified field is affected, and the ValRep list remains in effect even when the occurrence is no longer the current occurrence. 

Once the DSP is loaded, the ValRep list of the field instance can be dynamically changed in the browser using the setValrep or setValRepArray API functions.

**Available On**  

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

ValRep Lists for Widgets

[getValrepArray](jsUniface_getValrepArray.md "Returns the ValRep of a field in the current occurrence as an array.")

setValrep

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")