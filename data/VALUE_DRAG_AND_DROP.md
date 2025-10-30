[📋 Table of Contents](../toc.md)

---

# Value and Representation

Use the Value and the Representation fields to define the image displayed for each possible value of this drag and drop widget. 

  * Valueactual value of the field (database or otherwise) when this item is selected. 

  * Representationthe image displayed when the field has this value.

Enter the desired image as `^GlyphName` or `@FileName`. 

Create an entry with a value of GOLD * to define the image displayed for any value of the field not individually listed. 

At run time, the appearance of this drag and drop widget is defined by the list in $valrep or in $fieldvalrep, if the list has been defined. 

If no ValRep has been defined, the current value of the field is used as the image specification. In this case, you can also use the syntax #BlobName to specify the image.