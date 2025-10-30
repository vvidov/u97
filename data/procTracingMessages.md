[📋 Table of Contents](../toc.md)

---

# Proc Tracing Messages

When the Debugger tracing setting is set to value 16 (trace all activate information), the $procerrorcontext information for the some errors appears in the message frame. 

Table 1. Errors Sent to Message Frame when traceprint = 16 Value  |  Error constant  |  Meaning   
---|---|---  
-50  |  <UACTERR_NO_SIGNATURE> |  Signature descriptor for the current component not found (in ULANA.DICT, USYSANA.DICT, URR file, or resource file). For example, the component name provided is not valid.  Signature descriptor found, but an interface is missing or invalid.  
-51  |  <UACTERR_SIGNATURE_ID> |  The identifier of the compiled component does not match the identifier in the signature descriptor (in ULANA.DICT, USYSANA.DICT, URR file, or resource file).   
-58  |  <UACTERR_NO_COMPONENT> |  The named component cannot be found.