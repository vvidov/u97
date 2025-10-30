[📋 Table of Contents](../toc.md)

---

# getitem

Copy an item from a list to a field or variable. 

getitem Target, List, N

getitem/id{/case} Target, List, Index

## Switches

  * /idget the item specified by Index from an associative list.

  * /caseboth the value and the case of Index must match the item in the list

## Parameters

  * Targetdestination of the copied item; can be a field, indirect reference to a field, variable, or an assignable function that can accept a string value. 

  * Listsource list of the item to be copied; can be string, or field (or indirect reference to a field), variable, or a function that evaluates to a string. 

  * Nnumber of the item in the list. (Items are numbered starting with 1.) It can be a constant, or a field (or indirect reference to a field), variable, or function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

  * Indexitem in an associative list; can be a string, or a field (or indirect reference to a field), variable, or function that evaluates to a string; it may not be an expression.

## Return Values

Table 1. Values returned in $status Value |  Description  
---|---  
0 |  No item was copied; Target is empty.   
>0 |  Sequence number of the list item that was copied.   
  
## Use

Allowed in all Uniface component types.

## Description

The getitem statement copies an item from List to Target. 

If List contains an associative list, and you don't use the /id switch, the item that is copied is the entire ValRep for the associative item. If N is -1, the last item from List is copied. Otherwise, if N does not refer to an existing item, no item is copied. 

## Associative Lists

Use the /id switch to get from an associative list the representation of the item whose value is Index. 

By default, matching Index with item values is not case-sensitive. For example, the following statement gets from $LIST$ the first item encountered whose value is ab, Ab, aB, or AB: 

     getitem/id $2, $LIST$, "ab"

Use the /case switch with /id to cause matching to be case-sensitive. For example, the following statement only gets an item whose value is ab: 

     getitem/id/case $2, $LIST$, "ab"

In the examples, an underlined semicolon ( ; ) represents the Uniface subfield separator (by default, GOLD ;) and an underlined exclamation point ( ! ) represents the retrieve profile character for logical NOT (GOLD !). 

## Example: Copying an Indexed List Item to a Variable

The following example copies the third item from an indexed list to the variable $1: 

     $valrep(DBMSFLD) = "rms;ora;syb;rdb"   ;"syb" copied to $1
    getitem $1, $valrep(DBMSFLD), 3

The same item could also be copied by treating the list as an associative list: 

     $valrep(DBMSFLD) = "rms;ora;syb;rdb"
    getitem/id $1, $valrep(DBMSFLD), "syb"   ;"syb" copied to $1

## Example: Copying an Associative List Item to a Variable

The following example looks in an associative list to find an item whose value is 'tue' and copies the corresponding representation to the variable $1: 

     $valrep(DATEFLD) = %\
    "mon=monday;tue=tuesday;wed=wednesday;weekend=sat!;sun"
    getitem/id $1, $valrep(DATEFLD), "TUE"    ;"tuesday" copied to $1

## Example: Treating an Associative List as an Indexed List

The following example treats the associative list as an indexed list and copies the entire third ValRep from the list to the variable $2: 

     $valrep(DATEFLD) = %\
    "mon=monday;tue=tuesday;wed=wednesday;weekend=sat!;sun"
    getitem $2, $valrep(DATEFLD), 3   ;"wed=wednesday" copied to $2

## Example: Finding Items in Associative Lists

The following example looks in an associative list to find the item whose value is weekend and copies the representation of that item to the variable $3. Finally, assuming that $3 now contains a list, it copies the first item in that list to $4. 

     $valrep(DATEFLD) = %\
    "mon=monday;tue=tuesday;wed=wednesday;weekend=sat!;sun"
    getitem/id $3, $valrep(DATEFLD), "weekend"   ;"sat;sun" copied to $3
    getitem $4, $3, 1   ;"sat" copied to $4

**Related Information**  

List Handling in Proc

$idpart

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")

$valuepart