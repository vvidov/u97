[📋 Table of Contents](../toc.md)

---

# $itemcount

Return the number of items in a list.

$itemcount(List)

## Arguments

Liststring containing the list to be checked.

## Return Values

Number of items in a list

## Description

The $itemcount function enables you to determine how many items are in a list before processing each item.

     $1 = 0
    $2 = $itemcount ("$mylist$")
    while $1 <= $2
    		$1 += 1
    endwhile

Table 1. History Version |  Change  
---|---  
9.1.01 |  Introduced  

**Related Information**  

List Handling in Proc

$idpart

$valuepart