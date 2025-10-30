[📋 Table of Contents](../toc.md)

---

# $idpart

Return the ID part of an associative list item. 

$idpart(AssociativeListItem)

## Return Values

ID part of an associative list item. 

## Use

Allowed in form, service, and report components 

## Description

For more information, see Lists and Sublists. 

## Example: Extracting the ID and Value of an Associative List Item

The following example shows how the $valuepart function can be used to extract the value part of an associative list item: 

    $1 = $idpart("Key=TheData")
    $2 = $valuepart("Key=TheData")
    ; results:
    ; $1 = "Key"
    ; $2 = "TheData"

**Related Information**  

List Handling in Proc

[Associative Lists](associativeLists.md "Each item in an associative list consists of a pair of associated values separated by an equal sign \(=\), such as a property and its value, or a value and its representation.")

[getitem](getitem.md "Copy an item from a list to a field or variable.")

$item

[$itemnr](itemnr.md "Return the list item that corresponds to a given sequence number in a list.")

$valuepart