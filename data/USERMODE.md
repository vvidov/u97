[📋 Table of Contents](../toc.md)

---

# UserMode

Specifies the setting of the ambient UserMode property for all OCXs in a Uniface application.

UserMode=DESIGN | RUN

## Arguments

  * DESIGNUserMode for all OCXs is false. The control instance is in a design-time instance of its container, which may have different behavior than the runtime version.

  * RUNUserMode is true. The control instance is in a running application, so functional behavior is defined by the OCX control.

Default value:  | None  
---|---  
File section:  |  [[ocx]](_OCX__A81D69D7FD7BAB23029D98B503678317.html "The \[ocx\] section is used to specify information about the environment in which OCXs run.")  
  
## Description

If this setting is not specified, the setting for the ambient UserMode depends on how the application is started: 

  * If the form component is run within the Development Environment using File ► Test, UserMode is false

  * In all other cases (including IDF.exe /tst), UserMode is true.