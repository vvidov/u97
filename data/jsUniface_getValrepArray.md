[📋 Table of Contents](../toc.md)

---

# getValrepArray

Returns the ValRep of a field in the current occurrence as an array.

Return=FieldObject.getValrepArray()

## Arguments

None

## Return Value

Returnthe ValRep of the field instance in the current occurrence as a JavaScript array. For example, in JavaScript Object Notation (JSON), such an object is represented as: 

     [  
    		["1", "paperback"],
      ["2", "hardcover"],
      ["3", "e-book"]
    ]

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

**Available On**  

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

ValRep Lists for Widgets

getValrep

setValrepArray

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")