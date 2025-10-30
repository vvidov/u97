[📋 Table of Contents](../toc.md)

---

# getValrep

Returns the ValRep of a field in the current occurrence.

Return=FieldObject.getValrep()

## Arguments

None

## Return Value

Returnthe valrep of the field instance in the current occurrence as a JavaScript object. For example, in JavaScript Object Notation (JSON), such an object is represented as: 

     {
      "1"   : "paperback",
      "2"   : "hardcover",
      "3"   : "e-book"
    }

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

**Available On**  

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

ValRep Lists for Widgets

[getValrepArray](jsUniface_getValrepArray.md "Returns the ValRep of a field in the current occurrence as an array.")

setValrep

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")