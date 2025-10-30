[📋 Table of Contents](../toc.md)

---

#  $columnsyntax

Set or return the syntax attributes for the field displayed in a column of a grid or multi-occurrence list.

$columnsyntax (Field) = AttributeList

Result = $columnsyntax (Field)

## Parameters

  * Fieldliteral field name, or a string, variable, function, or parameter that evaluates to a string containing the field name

  * AttributeListlist of field syntax attributes; can be a string, field (or indirect reference to a field), variable, or function that evaluates to a Uniface list or an empty string. Although commas can be used when setting attributes, the retrieved list always uses GOLD ; as the separator.

Table 1. Allowed Field Syntax Attributes  Code  |  Description   
---|---  
NED |  Do not allow this field to be edited.   
NPR |  Do not prompt this field.   
HID |  Hide field. No display, no edit and no prompt. (Equivalent to NDI, NED, and NPR.)  Not valid in character mode ($GUI =$CHR ).   
DIM |  Do not allow editing or prompt this field. In GUI mode, the field is dimmed; in character mode, it is equivalent to NED and NPR.   
YDI |  Display this field.   
YED |  Allow this field to be edited.   
YPR |  Prompt this field.   
  
## Use

Allowed in form and report components

## Description

Use the $columnsyntax function to retrieve or set the syntax attributes of a collection of fields in the same column. For example, you can use this function to hide and show columns in a grid or multiple occurrence list.

The column syntax can only be reset by an explicit call with an empty string. The structure editor functions ^CLEAR and ^RETRIEVE have no influence on the column syntax. 

## Combining $columnsyntax and $fieldsyntax

The field syntax that is applied to a field is the result of the field syntax attributes set in the model, with $columnsyntax (affecting the field in multiple occurrences), and with $fieldsyntax (affecting the field in a specific occurrence). 

The $fieldsyntax and $columnsyntax functions operate independently. Thus, if a field is set to No Prompt (NPR) with $fieldsyntax, it cannot be reset using $columnsyntax()="". Similarly, If a field is hidden, it cannot be made visible by making the column visible.

For example: 

  1. Hide the column for field FLD_B: $columnsyntax(FLD_B)="HID"

  2. Hide field FLD_B in the current occurrence: $fieldsyntax(FLD_B)="HID"

Because the column has already been hidden, no change is visible.

  3. Show the column again: $columnsyntax(FLD_B)=""

The column is displayed, but the FLD_B hidden by $fieldsyntax remains hidden.

Table 2. Effect of Modeled Field Syntax Combined With $columnsyntax and $fieldsyntax Application Model  |  $columnsyntax  |  $fieldsyntax  |  Result   
---|---|---|---  
NED,NPR,NDI |  YED,YPR,YDI |  |  All fields in the column can be edited, get focus, and display the content.   
NED,NPR,NDI |  YED,YPR,YDI |  NED  |  All fields in the column can be edited, get focus, and display the characters, with the exception of the field in the current occurrence which is non-editable.   
|  NED,NPR,NDI |  YED,YPR,YDI |  All fields in the column are hidden and only one field is displayed in the default entity.  In the grid, the column is hidden but the field in the default entity can still be edited and get focus.  
  
Table 3. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

$fieldsyntax