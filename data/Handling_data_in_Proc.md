[📋 Table of Contents](../toc.md)

---

# Data Handling in Proc

The Proc language enables you to convert data from one type to another, perform arithmetic operations, extract data values, and perform string substitution. Uniface carries out implicit type conversion whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types. The Proc language also provides a number of functions that allow you to convert from one data type to another.

**Subtopics**

  * Implicit Type Conversion  
Uniface implicitly converts the data type whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types. 
  * [Explicit Type Conversion](Explicit_type_conversion.md)  
The Proc language provides a number of functions that allow you to convert from one data type to another. 
  * Extracting Values From Numeric Data  
When you are working with data stored as a Numeric or Float value, you can extract information such as the integer part or the fractional part of a value. This extraction is done with a numeric extraction parameter. 
  * [Extracting Values From String Data](Extracting_values_from_string_data.md)  
When you are working with data stored as a string, you can extract substrings from the total string. This extraction is done by specifying the offset within the string, indicating from which position you want to extract the substring. 
  * Substitution in String Values  
When creating a string constant, it is often useful to substitute the current value of a field, variable, or function. This is done by using two percent signs (%%) followed immediately by the name of the field, variable, or function. 
  * [Case Conversion](caseConversion.md)  
You can use Proc statements and functions to convert string from uppercase to lowercase or from lowercase to uppercase. The default conversion behavior is determined by the values of NLS assignment settings and Proc functions, which control locale-based processing.
  * Syntax Strings for Pattern Matching  
Uniface enables you to determine if the data in a string value matches a desired pattern using syntax strings. A syntax string is a group of characters and syntax codes (#, *, &, @, ~, ?, (, ), %, and ^) enclosed in single quotation marks ('). 
  * [Date and Time Data](Date_and_time_data.md)  
Uniface offers a wide variety of data types for date and time values.
  * Internal Data Format  
The internal format is a standard format based on the data type of the data concerned, usually combined with the packing code definition. No additional external formatting (such as a display format) is applied. Uniface handles all data in components in the internal format. 

**Related Information**  

[Data Types](Data_types.md "Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage.")

Operators

[Date and Time Constants](Date_and_time_constants.md "To create date and time constants, each unit of date and time has its own code which can only be used in combination with numeric integer constants.")