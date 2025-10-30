[📋 Table of Contents](../toc.md)

---

# setSyntaxProperties

Sets multiple syntax properties for a field.

FieldObject.setSyntaxProperties(SyntaxProperties)

## Arguments

SyntaxPropertiesa JavaScript object with property name-value pairs.

## Exceptions

The following exceptions may be thrown:

  * [uniface.InvalidSyntaxPropertyException](jsUniface_InvalidSyntaxPropertyException.md "Exception thrown if the name of the syntax property specified as a parameter is invalid.")

  * [uniface.InvalidDataObjectException](jsUniface_InvalidDataObjectException.md "Exception thrown if the object on which the function is called is no longer valid.")

## Description

SyntaxProperties may specify syntax properties that the field already has, in which case the existing property value is overwritten with the new value, or properties that the field does not yet have, in which case the field gets that additional property. 

The initial values of a DSP field's widget properties can be set in the Define (Component) Field Properties dialog, or they can be set in Proc using $fieldsyntax. The can be retrieved in JavaScript using the getDeclarativeSyntax function.

Once the DSP is loaded, the values of these properties can be dynamically changed in the browser using the setSyntaxProperty and setSyntaxProperties API functions.

You can use the clearSyntaxProperties function to reset the field's syntax properties to their initial values.

Table 1. Syntax Properties Supported by the JavaScript APIProperty | JavaScript Data Type | Values | Description/Remarks  
---|---|---|---  
NED | Unsupported. Use property html:readOnly instead |  | No edit allowed in this field.   
DIM | Unsupported. Use property html:disabled instead |  | Dim field. No edit and no prompt.  
ENT | string | Uniface entry format string | Syntax for data entry. For example, "&*" (zero or more [a-zA-Z]). For more information, see [Field Syntax Definitions](fieldSyntaxDefinitions.md "You can use formats, allowed characters and shorthand codes in field syntax definitions.").  
LEN | object | { min: Number, max: Number } | Length of field or subfield.  
ASC | boolean |  | ASCII, in Unicode range 00-7F   
BRM | boolean |  | Check that brackets match.   
DIG | boolean |  | Digits only (0-9)   
DLS | boolean |  | Delete leading spaces.   
DLZ | boolean |  | Delete leading zeros.   
LOW | boolean |  | All lowercase   
MAN | boolean |  | Mandatory field (minimum length of one).   
NUM | boolean |  | Numbers only (0-9, . + -)   
RCS | boolean |  | Replace contiguous spaces with one space.   
UPC | boolean |  | All uppercase   
  
## Example: setSyntaxProperties

The following example specifies that fieldx can contain only 3 to 5 digits:

     fieldx.setSyntaxProperties (
      {"DIG"   : true,
       "LEN"   : { "min" : 3,  "max" : 5 }
      }
    )

**Available On**  

[uniface.Field](jsUniface_Field.md "The uniface.Field object provides access to selected properties of the field that it represents. It is returned by the getField function of uniface.Occurrence.")

**Related Information**  

[Field Syntax Definitions](fieldSyntaxDefinitions.md "You can use formats, allowed characters and shorthand codes in field syntax definitions.")

[clearSyntaxProperties](jsUniface_clearSyntaxProperties.md "Restores the initial values of a field's syntax properties.")

[getDeclarativeSyntax](jsUniface_getDeclarativeSyntax.md "Return a JavaScript object containing the field syntax properties as defined in the field's definition.")

[getSyntaxProperties](jsUniface_getSyntaxProperties.md "Retrieves field syntax properties that were set in the browser \(using the setSyntaxProperty or setSyntaxProperties functions\).")

setSyntaxProperty

[$fieldsyntax](fieldsyntax.md "Set or return the syntax attributes of the specified field.")