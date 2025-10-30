[📋 Table of Contents](../toc.md)

---

# image

Uniface data type containing binary data.

image ParameterName : Direction

image VariableName

## Use

Use in params and variables blocks to define the data type of a parameter or variable. The data type can be selected when defining fields, global variables, and component variables.

## Description

Use the image data type for fields that contain images from the database, glyphs, disk files, or third-party filters. 

No arithmetic operations can be applied to this kind of data. 

It is not possible to directly compare two parameters, variables, or fields that use the data type raw or imagethey will always evaluate to True. An alternative is to calculate and compare a hash of the data. For more information, see [Comparing raw or image Data](DataTypeRaw_631E9870497FBF59BBA7BC58F3347E27.html#reference_631E9870497FBF59BBA7BC58F3347E27__example_9A6BC4D8CC8046E7B39BC53F7491AA4B).

**Related Information**  

Image Handling

Data Handling in Proc

Packing Codes for Other Data