[📋 Table of Contents](../toc.md)

---

# getLabel

Returns the a Label object that represents the label associated with a field in the Occurrence.

Return=Occurrence.getLabel(Field)

## Arguments

Fieldname of a Field in the Occurrence.

## Return value

Returnuniface.Label object representing the label of a Field in this Occurrence.

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Example: Setting the Label of a Field in an Occurrence

    var vInstance = uniface.getInstance("MY_DSP");
    var vEntity = vInstance.getEntity("ORDER.ACME");
    var vOcc = vEntity.getOccurrence(0);
    var vField = vOcc.getField("CUSTOMER");
    
    // Set the label of field CUSTOMER
    var vLabel = vOcc.getLabel("CUSTOMER") // Same as vOcc.getField("CUSTOMER").getLabel();
    vLabel.setText("Client: ")

**Available On**  

uniface.Occurrence