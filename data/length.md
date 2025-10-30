[📋 Table of Contents](../toc.md)

---

# $length

Return the length of the specified argument.

$length (Argument)

## Arguments

Argumentstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. If the data type of Argument is string, any leading spaces and embedded spaces are counted, but trailing spaces are not.

## Return Values

The function $length returns the length of the argument.

## Use

Allowed in form, service, session service, entity service, and report components

## Description

The function $length returns the length of the argument.

## Example: Using $length

The following example shows the results of using $length with variables of type string, numeric, and floating-point:

     ; str1 is a string
    ; num1 is a numeric
    ; float1 is a float
      
    str1 = "-1,234.56"  
    num1 = -123456  
    float1 = -1234.56  
      
    strlength  =  $length(str1)   ; strlength = 9  
    numlength  =  $length(num1)   ; numlength = 7  
    floatlength = $length(float1) ; floatlength = 8
    
    powerlength = $length($power(2,10)) ; powerlength = 4  

**Related Information**  

[length](length.md "Return the number of characters in the specified string.")