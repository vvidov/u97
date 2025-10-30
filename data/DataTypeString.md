[📋 Table of Contents](../toc.md)

---

# string

Uniface data type specifying a sequence of characters that is treated as text.

string ParameterName : Direction

string VariableName

## Use

Use in params and variables blocks to define the data type of a parameter or variable. The data type can be selected when defining fields, global variables, and component variables.

## Description

Uniface uses UTF-8 as its internal character set, so the string can contain Unicode characters. String data can include numbers and other numerical symbols but is treated as text.

A string value is enclosed in double quotation marks (" ").

    variables
      string  vDepartment, vManager
    endvariables

**Related Information**  

[String Constants](String_constants_5C8EF90ED557CACD95016D037EA7F484.html "A string constant is enclosed in double quotation marks \("\). Any ASCII character is a valid character in a constant string. A block of text defined with the blockdata instruction can also be a string constant.")

Packing Codes for Other Data

Substitution in String Values

Extracting Values From String Data

Syntax Strings for Pattern Matching

[Case Conversion](caseConversion.md "You can use Proc statements and functions to convert string from uppercase to lowercase or from lowercase to uppercase. The default conversion behavior is determined by the values of NLS assignment settings and Proc functions, which control locale-based processing.")