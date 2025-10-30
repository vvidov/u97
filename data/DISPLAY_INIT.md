[📋 Table of Contents](../toc.md)

---

# $DISPLAY_INIT

Change the init option in the device translation table. 

$DISPLAY_INIT = Option

## Arguments

Table 1. Options Available with init and $DISPLAY_INIT Option  |  Description   
---|---  
0 or setting not mentioned  |  Causes all video attributes to be reinitialized at the end of a display.   
1  |  Same as 0, but specifies the display as a stratus v102 display   
2  |  Same as 0, but specifies the display as an HP terminal   
3  |  Same as 0, but specifies the display as an HP terminal.   
4  |  Allows video attributes to be initialized just before the next display, instead of at the end of the previous display. Also, the initialization will not occur when the cursor is already on the correct position for the next display and the attributes are equal to the incoming video attributes. This provides better perfromance than the options 1 through 3.   
  
## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

$DISPLAY_INIT allows you to change the init option of the device translation table without creating a new device translation table. The possible values for Option are shown in the following table. If $DISPLAY_INIT is not mentioned, the default setting is 0. 

## Example: $DISPLAY_INIT

    $DISPLAY_INIT = 4

**Related Information**  

[Device Translation Tables](Device_translation_tables_IS.md "Device translation tables handle output to screens and printers. They map Uniface logical functions onto device functions, making it possible for Uniface to support a wide variety of hardware platforms, including their output devices.")

Session Mnemonics