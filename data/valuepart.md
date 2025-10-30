[📋 Table of Contents](../toc.md)

---

# $valuepart

Return the value part of an associative list item. 

$valuepart(AssociativeListItem)

## Return Values

Value part of an associative list item. 

## Use

Allowed in all Uniface component types.

## Description

For more information on the structure of lists, see [Lists and Sublists](Lists_of_items.md "A list is a group of related items homogeneous items collected into a single unit, the list. Every item in a list is assumed to have the same structure."). 

## Example: Extracting the ID and Value of an Associative List Item

The following example shows how the $valuepart function can be used to extract the value part of an associative list item: 

    $1 = $idpart("Key=TheData")
    $2 = $valuepart("Key=TheData")
    ; results:
    ; $1 = "Key"
    ; $2 = "TheData"

**Related Information**  

[List Handling in Proc](listHandling.md "Uniface provides Proc instructions that enable you to build lists, retrieve items from lists, and sort lists based on various criteria.")

[Associative Lists](associativeLists.md "Each item in an associative list consists of a pair of associated values separated by an equal sign \(=\), such as a property and its value, or a value and its representation.")

[getitem](getitem.md "Copy an item from a list to a field or variable.")

[$idpart](idpart.md "Return the ID part of an associative list item.")

[$item](item.md "Return the value that corresponds to a given ID in an associative list.")

[$itemnr](itemnr.md "Return the list item that corresponds to a given sequence number in a list.")