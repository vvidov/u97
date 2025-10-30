[📋 Table of Contents](../toc.md)

---

# $webresponsetype

Returns a value indicating the response expected by the browser for the current DSP component instance.

$webresponsetype

## Return Values

Returns a value indicating the response expected by the browser for the current component instance. The value determines the meaning of $webinfo("input") values.

Table 1. Valid Values Returned by $webrequesttype Value |  Meaning  
---|---  
"FULLPAGE" |  The expected output is a full set of data, definitions, and layout   
"UPDATE" |  The expected output is data only.   
  
## Use

Use in dynamic server pages only.

## Description

This function is typically used in a Set State trigger to determine whether to invoke the weblayout and webdefinitions statements. 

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

Set State