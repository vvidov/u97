[📋 Table of Contents](../toc.md)

---

# $totlines

Return the total number of lines available on the page for printing. 

$totlines

## Return Values

Table 1. Values returned in $totlines  Value  |  Meaning   
---|---  
0  | Uniface is not printing ($printing = 0); $status is set to an empty string ("")  
>0 | Total number of lines available for printing, _excluding_ the header and trailer frames. Uniface is printing ($printing = 1)  
  
## Use

Allowed in form and report components (and in service components that are not self-contained). 

## Description

The $totlines function is a useful way of logging how a report is formatted for print. For example, you might want to warn users if their occurrence has spread over two pages. Another use for $totlines is to calculate the current line number. 

## Example: Calculating the Current Line Number 

The following example uses $totlines and $lines to calculate the current line number: 

    $1 = ($totlines - $lines)

## Example: Checking if Entity Fits on Page

The following example uses $totlines to check whether an entity can fit on a page, and prints a message if it cannot fit on the page: 

    ; Leave Printed Occurrence trigger
    
    if (($totlines - $framedepth) < 0)
       putmess "%%$entname%%% didn't fit on 1 page: see page %%$page%%%."
    endif

**Related Information**  

[$lines](lines.md "Return the number of lines remaining on the current page.")

[$printing](printing.md "Return a status indicating whether the current component is printing.")

[$framedepth](framedepth.md "Return the number of lines needed to print a frame as drawn on the component, without allowing for expansion")