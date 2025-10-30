[📋 Table of Contents](../toc.md)

---

# setValrep

Set the ValRep for a field in the current occurrence.

FieldObject.setValrep(ValRep)

## Arguments

ValRepnew valrep of the field instance, as a JavaScript object or an array . 

For example, in JavaScript Object Notation (JSON), an object is represented as: 

     {
      "1"   : "paperback",
      "2"   : "hardcover",
      "3"   : "e-book"
    }

An array is represented as:

     [
      ["1", "paperback"],
      ["2", "hardcover"],
      ["3", "e-book"]
    ]

![Note icon](../images/note_icon.gif)Note: The order in which items are displayed may vary when a JavaScript object is specified, depending on the browser. To ensure that the order is kept, use an array a parameter, or use setValrepArray. 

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

[setValrepArray](jsUniface_setValrepArray.md "Set the ValRep for a field in the current occurrence using an array. This ensures that the specified order of value-representation pairs is kept.")

[getValrep](jsUniface_getValrep.md "Returns the ValRep of a field in the current occurrence.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")