[📋 Table of Contents](../toc.md)

---

# $page

Return the current page number. 

$page

## Return Values

Table 1. Values returned in $page Value  |  Meaning   
---|---  
0  | Uniface is not printing (that is, $printing is 0)  
>0  |  Number of the page currently being printed.   
  
## Use

Allowed in presentation components (and in service components that are not self-contained). 

## Description

You can use $page to assign the page number to dummy fields in header or trailer frames. 

If you are not printing, it returns zero when used in the Frame Gets Focus trigger of a header or trailer frame.

The Proc code in the following example assigns the page number to the dummy field REPORTPAGE in the trailer frame. The trailer frame has the Suppress Print if Empty property selected, which means that it does not appear if REPORTPAGE has no value. (right-click the frame and choose Printing ► Suppress Print if Empty.)

The first page of the report is a cover sheet that is not numbered; subsequent pages are numbered starting at 1. Because of the unnumbered page, the value of REPORTPAGE is one less than the value supplied by $page. 

    ; trigger: Frame Gets Focus of TRAILER frame
    
    if ($page = 1) ;if on first page done ;take no action
       done
    else
       REPORTPAGE = $page - 1
    endif

**Related Information**  

[$lines](lines.md "Return the number of lines remaining on the current page.")

Frame Gets Focus