[📋 Table of Contents](../toc.md)

---

# setValue

Sets the text of the specified field label.

LabelObject.setValue(Value)

## Arguments

Valuenew value for the field.

## Exceptions

The following exceptions may be thrown:

  * [uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.")

## Example: Setting the Text of a Label

A Label object can be obtained from an occurrence or from a field, so the following statements are equivalent. 

     vText = this.getEntity("ENT1").getOccurrence(0).getField("NAME").getLabel().setValue("Family Name");

     vText = this.getEntity("ENT1").getOccurrence(0).getLabel("NAME").setValue("Family Name");

**Available On**  

[uniface.Label](jsUniface_Label.md "The uniface.Label object provides access to selected properties of the label it represents. It is returned by the getLabel function of uniface.Occurrence and the uniface.Field objects.")

**Related Information**  

[getValue](jsUniface_getValue_Label.md "Returns the text of the specified label.")