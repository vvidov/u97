[📋 Table of Contents](../toc.md)

---

# $TIMEOUT

Generate an asynchronous interrupt after an inactive period. 

$TIMEOUT {=} _Minutes_

## Defaults

Assignment file: | Any application assignment file  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$TIMEOUT generates an asynchronous interrupt after Minutes minutes have elapsed during which the user has not been active in the application; a new interrupt is generated after each period of Minutes in which the user has not been active. A maximum of 60 minutes can be set. 

The interrupt message contains the string 'Timeout'. This interrupt can be handled in an Asynchronous Interrupt trigger, allowing the application to be closed cleanly. 

For example: 

    ; Asynchronous Interrupt trigger
    if ($result = "Timeout")
    ; perform close-up activities
    ...
    apexit
    endif

This setting is available only on the following platforms: 

  * OpenVMS, using character mode (that is, $GUI=$CHR) 

  * Microsoft Windows 

## Example: $TIMEOUT

    [SETTINGS]
    $TIMEOUT = 20