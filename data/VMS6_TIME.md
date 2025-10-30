[📋 Table of Contents](../toc.md)

---

# $VMS_6_TIME

Treat time functions as in VMS 6.

$VMS_6_TIME {=} TRUE | FALSE

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | None  
  
## Description

Use $VMS_6_TIME = TRUE to force Uniface 8.4 and Uniface 9 to use VMS 6 functionality. The default is FALSE, that is, Uniface 8.4 and Uniface 9 will use the VMS 7 functionality.

Uniface 8.4 and Uniface 9 use the VMS 7 time functionality, which is based on the results of SYS$MANAGER:UTC$TIME_SETUP.COM, whereas Uniface 8.3.xx used the VMS 6 functionality, which used localtime.

The time functions ($clock, $time, $datim, and $date) differ by one hour from Uniface 8.3.xx to Uniface 8.4 and Uniface 9 on a VMS system, due to the change in the VMS 7 OS.