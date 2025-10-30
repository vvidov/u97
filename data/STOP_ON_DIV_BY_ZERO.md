[📋 Table of Contents](../toc.md)

---

# $STOP_ON_DIV_BY_ZERO

Handle 4GL division by zero as in V6. 

$STOP_ON_DIV_BY_ZERO {=} TRUE | FALSE

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | True  
  
## Arguments

  * TRUEapplication exits when division by zero occurs (default). 

  * FALSEUniface sets the result to zero when division by zero occurs and sets $procerror to PROCERR_DIVIDE. 

## Description

$STOP_ON_DIV_BY_ZERO determines whether Uniface will exit when a division by zero occurs in 4GL code, or continue, setting the division result to zero. 

![Caution icon](../images/caution_icon.jpg)Caution:

This setting should not be used unless absolutely necessary. Allowing division by zero to occur in programming is not recommended as it could cause problems. This setting is available only for users of version 6 who have previously relied on this behavior. 

## Example: $STOP_ON_DIV_BY_ZERO

    $STOP_ON_DIV_BY_ZERO = FALSE