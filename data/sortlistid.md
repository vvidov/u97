[📋 Table of Contents](../toc.md)

---

# $sortlistid

Sort an associative list in which the value part of each list item is an indexed list.

$sortlistid (List, "SortElement{:SortOptions} {;SortElement{:SortOptions}}")

Syntax of SortOptions: 

{Order} {Unique} {Type} 

## Parameters

  * Listfield or variable that evaluates to a Uniface list to be sorted. The list can be an associative list of Id=Value pairs, such as a ValRep list or property list, an indexed list, or an indexed list of sub-lists.

  * SortElementelement of an associative list, or a sublist element, on which to sort:

    * $idpartsort on the IdPart of an associative list

    * $valuepartsort on the ValuePart of an associative list

    * $string(SublistItemId)sort on the IdPart of an associative sublist

    * SublistItemNrsort on the sequence number of an indexed sublist

For a multi-level sort, you can specify multiple SortElement:SortOptions definitions as a Uniface list or as a comma-separated list.

  * SortOptionsone or more options that specify the sort order, uniqueness, and NLS sorting rules. They can be defined in any order, separated by spaces. If a SortElement is specified without sort options, the data is sorted in ascending order. 

Table 1. Sort Options Sort Option |  Valid Values |  Meaning  
---|---|---  
Order |  ascending | A descending | D |  Sort order  
Unique |  unique | U |  Keep only unique items; discard duplicates. For more information, see [Removing Items with Duplicate Values](usingSortOptions_8A0D53FC563E4D239D50B3F7FD6A841D.html#concept_8A0D53FC563E4D239D50B3F7FD6A841D__example_9E37279808CAC8884C906D7CED5D45D7).  
Type |  |  Determines how sorting is performed by specifying the locale, case sensitivity, level, or data type. If not specified, the default is nlslocale.  
nlslocale | NLS |  Sort as a string using the value of $nlssortorder. If this is not set, the value of $nlslocale is used. If this is not set, a binary sort is performed. For more information, see Sorting Based on Locale.  
CaseSensitive | CS | classic |  Sort as a case-sensitive string, ignoring locale-based sorting conventions.  
CaseInsensitive | CI |  Sort as a case-insensitive string, using the 1-to-1 character matching for Unicode uppercase and lowercase rules.   
level |  Sort data as level ID (n.n.n), so that 9.2 is sorted before 10.1. For more information, see [Sorting by Hierarchical Level](usingSortOptions_8A0D53FC563E4D239D50B3F7FD6A841D.html#concept_8A0D53FC563E4D239D50B3F7FD6A841D__section_35785EB1556074CC5F64D3767D962055).  
![Note icon](../images/note_icon.gif)Note: When specifying the following sort options, it is assumed the data is in a format that can be interpreted as the specified data type. For more information, see [Sorting Using Data Type](usingSortOptions_8A0D53FC563E4D239D50B3F7FD6A841D.html#concept_8A0D53FC563E4D239D50B3F7FD6A841D__example_C195A36343D2852340C620C2A92EF6DF).  
Numeric |  Sort data as Numeric  
Float |  Sort data as Float  
Boolean |  Sort data as Boolean  
Date |  Sort data as Date  
Time |  Sort data as Time  
![Note icon](../images/note_icon.gif)Note: When specifying the following sort options, Uniface converts the data to the specified data type before sorting:  
$number |  Sort Data as $number (String)  
$float |  Sort Data as $float (String)  
$boolean |  Sort Data as $boolean (String)  
$date |  Sort Data as $date (String)  
$time |  Sort Data as $clock (String)  
$datim |  Sort Data as $datim (String)  
$string |  Sort Data as $string (String)  
  
## Return Values

Returns the sorted list.

Table 2. Sort List Errors Commonly Returned in $procerrorError | Error Constant | Meaning  
---|---|---  
-1112 | UPROCERR_OPTION | SortOption: Ascending assumed: When an option starts with an "A" and is not "A" / "ASC" / "ASCENDING"  
SortOption: Descending assumed: When an option starts with an "D" and is not "D" / "DESC" / "DESCENDING"  
SortOption: Unique assumed: When an option starts with an "U" and is not "U" / "UNI" / "UNIQUE"  
SortOption: Invalid option: When an option can't be recognized  
SortOption: Duplicate order: When an Ascending is defined over a Descending v.v.  
SortOption: Duplicate type: When a DataType or $Typing is defined twice.  
-1101 | UPROCERR_FIELD | SortOption: Field does not exist For sort "entity" when a fieldname is wrong or excluded   
-1129 | UPROCERR_ITEM | SortOption: SubItemId does not exist  
SortOption: SubItemNr does not exist   
  
## Use

Allowed in all components

## Description

In an associative list with sublists, $sortlistid enables to sort on the basis of a sublist item. 

By default, $sortlistid sorts on the value part of a list item, in ascending order. Sorting is only done on the first 8K of item data. 

The values of $nlssortorder and $nlslocale determine whether locale-based sorting rules are applied. For more information, see Sorting Based on Locale.

For more information, see Sorting Data in Proc.

## Example: Sorting on a Sublist Item

     ;Construct an associative list of countries and their international calling codes
    vList = ""
    putitem/id vList "1", "Netherlands;31"
    putitem/id vList "2", "Canada;1  "
    putitem/id vList "3", "United Kingdom;44"
    putitem/id vList "4", "United States;1"
    putitem/id vList "5", "Japan;81"
    putitem/id vList "6", "Australia;61"

To sort this list in descending order by calling code, specify the second sublist item and the descending sort option: 

     vSortedList = $sortlistid (vList, "2: descending numeric")

The resulting order of the items in vSortedList will be:

     5 = Japan;81
    6 = Australia;61
    3 = United Kingdom;44
    1 = Netherlands;31
    2 = Canada;1;
    4 = United States;1

Table 3. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

List Handling in Proc

Sorting Data in Proc

Sorting Lists and Sublists

Sorting Based on Locale

sort/list

$sortlist

[$nlssortorder](nlssortorder.md "Set or return the current sequencing rules to apply when sorting strings in entities and lists, or reading occurrences from the hitlist.")