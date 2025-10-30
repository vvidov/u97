[📋 Table of Contents](../toc.md)

---

# fieldsyntax

Set the syntax attributes of the specified field. 

fieldsyntax Field, AttributeList

## Parameters

  * Fieldliteral field name or a string, variable, function, or parameter that evaluates to a string containing the field name

  * AttributeListstring, or field (or indirect reference to a field), variable, or function that evaluates to an empty string or a comma-separated list of field syntax attributes. 

## Return Values

None. 

## Use

Allowed in all components except self-contained services.

## Description

The fieldsyntax statement dynamically sets the syntax attributes of Field for the currently active occurrence. 

If AttributeList contains an empty string, the syntax of Field is reset. The structure editor function ^CLEAR also resets the field syntax. Since the structure editor function ^RETRIEVE carries out an implicit ^CLEAR, this also resets field syntax. 

## Specifying the Parameters

Table 1. Field Syntax Attributes Code  |  Description   
---|---  
NDI |  Do not display the contents of this field.  ![Note icon](../images/note_icon.gif)Note: NDI is a static propertyit can only be set before the Proc edit statement is executed.  
NED |  Do not allow this field to be edited.   
NPR |  Do not prompt this field.  Not available in the Web environment.   
HID |  Hide field. Do not display, edit, or prompt this field. (Equivalent to NDI, NED, and NPR.)  Not valid in character mode ($GUI =$CHR ).   
DIM |  Do not allow editing or prompt this field. In GUI mode, the field is dimmed; in character mode, it is equivalent to NED and NPR.   
YDI |  Display this field.   
YED |  Allow this field to be edited.   
YPR |  Prompt this field.   
  
![Note icon](../images/note_icon.gif)Note: The field syntax codes YDI, YED, and YPR cannot be set declaratively. They can only be set using $fieldsyntax and fieldsyntax. 

## Example: fieldsyntax

The following example sets the field syntax for field DISCOUNT_2 to No Edit and No Prompt, if the value in the field DISCOUNT_1 is not zero: 

     if (DISCOUNT_1 != 0)
       fieldsyntax DISCOUNT_2, "NED,NPR"
    endif

**Related Information**  

Field Syntax

[$fieldsyntax](fieldsyntax.md "Set or return the syntax attributes of the specified field.")

[$fieldname](fieldname.md "Return the name of the current field or check for the presence of a specified field in the component.")