[📋 Table of Contents](../toc.md)

---

# uniface.Label

The uniface.Label object provides access to selected properties of the label it represents. It is returned by the getLabel function of uniface.Occurrence and the uniface.Field objects.

## Functions

Table 2. Data Manipulation Functions Function |  Description  
---|---  
[getValue](jsUniface_getValue_Label.md "Returns the text of the specified label.") |  Sets the text of the label.  
setValue |  Returns the text of the label.  
  
## Description

The functions available on the Label data object make it possible to dynamically change the label of a field. The Label object is returned by the getLabel function on the Field and Occurrence data objects.

## Example: Setting the Label of a Field in an Occurrence

    var vInstance = uniface.getInstance("MY_DSP");
    var vEntity = vInstance.getEntity("ORDER.ACME");
    var vOcc = vEntity.getOccurrence(0);
    var vField = vOcc.getField("CUSTOMER");
    
    // Set the label of field CUSTOMER
    var vLabel = vOcc.getLabel("CUSTOMER") // Same as vOcc.getField("CUSTOMER").getLabel();
    vLabel.setText("Client: ")

**Subtopics**

  * [getValue](jsUniface_getValue_Label.md)  
Returns the text of the specified label.
  * setValue  
Sets the text of the specified field label.

**Related Information**  

[getLabel](jsUniface_getLabel.md "Returns the uniface.Label object that represents the Field's label.")

[getLabel](jsUniface_getFieldLabel.md "Returns the a Label object that represents the label associated with a field in the Occurrence.")