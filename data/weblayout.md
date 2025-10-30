[📋 Table of Contents](../toc.md)

---

# weblayout

Copies the Web layout of the dynamic server page instance and prepares to send it to Web browser.

weblayout {FileName} 

## Parameters

FileNamename of a file containing the Web layout. If not specified, the layout is copied from the Repository definitions.

## Return Values

Table 1. Values Returned in $status and $procerror Value |  Meaning  
---|---  
0 |  Success  
<0 |  An error occurred. $procerror contains the exact error.   
  
## Use

Only for use in dynamic server pages.

## Description

The weblayout copies the layout of a DSP component instance, either from an external file or from an internal layout, into the $webinfo("LAYOUT") channel, in preparation for sending the page to the browser. 

## Example: Set State for DSP

The default code of the DSP Set State trigger generates the initial page or a page updated, depending on the value of $webresponsetype. The following example shows a simplified version of this code (excluding the error handling.)

    selectcase $webresponsetype
    case "UPDATE"         ; Update page
      websave               ; Generate data
    
    case "FULLPAGE"       ; Initial page
      weblayout             ; Generate layout
      webdefinitions        ; Generate component definitions
      websave               ; Generate data
    endselectcase

Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

[$webinfo](webinfo.md "Return or set information about the current web request.")