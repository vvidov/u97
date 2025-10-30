[📋 Table of Contents](../toc.md)

---

# $NUM_SPACE_CMP_ZERO

Determine the result when Uniface compares a numeric space to 0. 

$NUM_SPACE_CMP_ZERO {=} TRUE | FALSE

## Arguments

  * TRUEreturn TRUE when comparing a numeric operand with a Space (" ") value to zero; default. 

  * FALSEreturn FALSE when comparing a numeric operand with a Space (" ") value to zero. 

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | TRUE  
  
## Description

$NUM_SPACE_CMP_ZERO determines the value that is returned when Uniface compares a space value (" ") in a numeric field to 0. 

![Note icon](../images/note_icon.gif)Note:  Prior to V6, this setting defaulted to FALSE. 

## Example: $NUM_SPACE_CMP_ZERO

    [SETTINGS]
    $NUM_SPACE_CMP_ZERO = TRUE