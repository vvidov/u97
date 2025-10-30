[📋 Table of Contents](../toc.md)

---

# Print

Location for handling the processing that should occur after the structure editor function ^PRINT is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| PRINT  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, an implicit print/ask is performed, which activates the standard Print form with the default value of DEFAULT for the print job model and All for the print mode.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Print trigger is activated by the structure editor function ^PRINT. 

## Description

This trigger is used for processing that is necessary prior to printing a report. Remember that adding Proc code in this trigger overrides the default action. If you intend to allow the user to print, you must use the Proc statements print or print/ask to activate the Print form: 

A print or print/ask statement in another trigger does not activate the Print trigger. 

**Related Information**  

[$printing](printing.md "Return a status indicating whether the current component is printing.")