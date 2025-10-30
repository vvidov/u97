[📋 Table of Contents](../toc.md)

---

# putitem

Add or replace an item in a list. 

putitem List, N, Source

putitem/id{/case} List, Index{, Source} 

## Switches

  * /idreplace a representation for the associative item whose value is Index, or append the item Index{=Source} to List. 

  * /casecauses matching to be case-sensitive; must be used with the /id switch

## Parameters

  * Listfield, an indirect reference to a field, a variable, or an assignable function that can accept a string value. The string should contain the list into which an item is to be copied. 

  * Sourcestring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The item in Source is copied into List. 

  * Nconstant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

  * Indexstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string; it may not be an expression. 

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
0 |  No item was replaced or added; Source is empty.   
>0 | Sequence number of the list item that was replaced or added.   
  
## Use

Allowed in all Uniface component types.

## Description

The putitem statement adds or replaces an item in List. 

To set the initial values in a list, it is easier to use a simple assignment. For example: 

    $valrep(DBMSFLD) = "rms;ora;syb;rdb" ;DBMSFLD is "rms;ora;syb;rdb"

## Indexed Lists

Use the putitem statement without switches to put Source into the Nth position of List. Items are numbered starting with 1. 

  * If N is -1, putitem appends Source as the last item in List. 

  * If N is 0 or if N <-1, List is not changed. 

  * Otherwise, the Nth item in List is replaced by Source. If N is greater than the number of items in List, empty items are created until the Nth item is reached. 

If List contains an associative list, the entire ValRep of the associative item is replaced by Source. 

An empty list cannot be distinguished from a list containing a single empty item. When an empty item is added to an empty list, the list remains empty. For example, after the following statements are executed, $LIST$ contains only one item: 

    $LIST$ = "" ;an empty list
    $1 = ""
    putitem $LIST$, -1, $1
    putitem $LIST$, -1, $1
    putitem $LIST$, -1, "Zeeland" ;$LIST$ contains "Zeeland"

Empty items that are added to a list that already contains at least one nonempty item are simply empty items. For example, after the following statements are executed, $LIST$ contains three items: 

    $LIST$ = "" ;an empty list
    $1 = ""
    putitem $LIST$, -1, "Limburg" ;$LIST$ contains "Limburg"
    putitem $LIST$, -1, $1 ;$LIST$ contains "Limburg;"
    putitem $LIST$, -1, "Zeeland" ;$LIST$ contains "Limburg;;Zeeland"

## Associative Lists

For associative lists, use the /id switch replace or append the specified item in the list. By default, matching Index with the item values is not case-sensitive. 

For example, the following statement replaces the first item in $LIST$ whose value is ab, Ab, aB, or AB with the item ab=Limburg or adds that item to the end of the list if none of these are found: 

    putitem/id $list$, "ab", "Limburg"

To make matching case sensitive, use the /case switch. For example, the following statement replaces or adds an item whose value is ab: 

    putitem/id/case $list$, "ab", "Limburg"

In the examples below, an underlined semicolon ( ; ) represents the Uniface subfield separator (by default, GOLD ;) and an underlined exclamation point ( ! ) represents the retrieve profile character for logical NOT (GOLD !).

## Example: Building an Indexed List 

The following example builds an indexed list with four items and copies the value of the third item to the variable $1: 

    ; initialize list
    ; valrep is "rms;ora"
    ; valrep is "rms;ora;syb"
    ; valrep is "rms;ora;syb;rdb"
    ; "syb" copied to $1
    
    $valrep(DBMSFLD) = "rms"
    putitem $valrep(DBMSFLD), -1, "ora"
    putitem $valrep(DBMSFLD), -1, "syb"
    putitem $valrep(DBMSFLD), -1, "rdb"
    getitem $1, $valrep(DBMSFLD), 3

## Example: Building an Associative List 

The following example builds an associative list with four items. It then looks for an item whose value is 'tue' and copies the representation of that item to the variable $1. In addition, it copies the representation of the item whose value is 'weekend' to $2. Finally, assuming that the $2 now contains a list, it copies the first item in that list to $3. 

    ; initialise list
    ; valrep is "mon=monday;tue=tuesday;wed=wednesday;weekend=sat!;sun"
    ; copy "tuesday" to $1
    ; copy "sat;sun" to $2
    ; copy "sat" to $3
    
    $valrep(DATEFLD) = "mon=monday"
    putitem/id $valrep(DATEFLD), "tue", "tuesday"
    putitem/id $valrep(DATEFLD), "wed", "wednesday"
    putitem/id $valrep(DATEFLD), "weekend", "sat;sun"
    getitem/id $1, $valrep(DATEFLD), "tue"
    getitem/id $2, $valrep(DATEFLD), "weekend"
    getitem $3, $2, 1

**Related Information**  

[Lists and Sublists](Lists_of_items.md "A list is a group of related items homogeneous items collected into a single unit, the list. Every item in a list is assumed to have the same structure.")

[List Handling in Proc](listHandling.md "Uniface provides Proc instructions that enable you to build lists, retrieve items from lists, and sort lists based on various criteria.")

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")