[📋 Table of Contents](../toc.md)

---

# $nlssortorder

Set or return the current sequencing rules to apply when sorting strings in entities and lists, or reading occurrences from the hitlist.

$nlssortorder =nlslocale | classic | binary

Result =$nlssortorder

## Parameters

Parameter |  Description   
---|---  
NLSLOCALE |  Applies locale-based sorting for strings, if $nlslocale is not set to classic.   
CLASSIC |  No locale-based sorting rules are applied.  
BINARY |  Binary ordering   
  
## Return Values

Returns a string indicating the sort order currently in use. 

## Use

Allowed in form and server page components, and in service and report components that are not self-contained. 

## Description

Use the $nlssortorder function to check, set, or change the way in which string data is sequenced by: 

  * Proc sort commands (sort, sort/list, $sort, and $sortlist)

  * The order by clause of the read statement. This is used to sort data in the hitlist (in other words, when the hitlist is sorted by Uniface, not the database).

The value $nlssortorder may be overridden by the Type option of Proc sort commands. 

Setting $nlssortorder in Proc overrides the value of the $NLS_SORT_ORDER assignment setting, if set. 

If $NLS_SORT_ORDER is not set, the value of $nlslocale is used. 

If $nlslocale is not set, the default sort order for strings is binary. 

## Example: $nlssortorder

The following example saves the current sorting order in general variable $1, and sets the current sorting order to BINARY: 

     ; save current sort order
    ; set sort order to BINARY
    ; sort country codes as binary
    ; restore original sort order
    
    $1 = $nls_sort_order
    $nls_sort_order = "BINARY"
    sort/e "COUNTRY_CODES", "CODE.COUNTRY:a"
    $nls_sort_order = $1

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

$NLS_SORT_ORDER

read

sort

sort/list

[$language](language.md "Return or set the current language code.")

$variation