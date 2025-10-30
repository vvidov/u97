[📋 Table of Contents](../toc.md)

---

# $NUM_NULL_CMP_ZERO

Determine the result when Uniface compares a numeric empty string to zero. 

$NUM_NULL_CMP_ZERO {=} TRUE | FALSE

## Defaults

Assignment file: | Client assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | TRUE  
  
## Arguments

  * TRUEreturn TRUE when comparing a numeric operand containing an empty string to zero; default

  * FALSEReturn FALSE when comparing a numeric operand containing an empty string to zero.

![Caution icon](../images/caution_icon.jpg)Caution:

Use the FALSE setting only in assignment files for end-user applications. Do not set $NUM_NULL_CMP_ZERO to FALSE in the assignment file for the Development Environment (idf.asn) or in an assignment file for any other Uniface application. 

## Description

$NUM_NULL_CMP_ZERO determines the value that is returned when Uniface compares an empty string (" ") in a numeric field to zero. 

When this setting is omitted, Uniface behaves as if $NUM_NULL_CMP_ZERO is TRUE. 

## Example: $NUM_NULL_CMP_ZERO

    [SETTINGS]
    $NUM_NULL_CMP_ZERO  = FALSE