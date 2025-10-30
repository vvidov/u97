[📋 Table of Contents](../toc.md)

---

# Sorting Data in Proc

Uniface provides Proc instructions for sorting entity occurrences in hitlists and lists created in Proc. It is possible to perform multi-level sorting, enabling you to sort by several fields, each with its own sort criteria.

You can use the following Proc instructions for sorting lists such as property lists, ValRep lists, and nested lists of various kinds.

Table 1. Proc Instructions for Sorting Data Proc |  Description  
---|---  
[$nlssortorder](nlssortorder.md "Set or return the current sequencing rules to apply when sorting strings in entities and lists, or reading occurrences from the hitlist.") |  Return or set the current sort ordering rules.  
sort |  Sort entities on one or more fields.  
[sort/list](sortlist.md "Sort an associative list, an indexed list, or an indexed list of sublists.") |  Sort an associative list, an indexed list, or an indexed list of sublists.   
[$sortlist](sortlist.md "Sort an associative list, an indexed list, or an indexed list of sublists.") |  Sort an associative list or an indexed list.  
[$sortlistid](sortlistid.md "Sort an associative list in which the value part of each list item is an indexed list.") |  Sort an associative list, an indexed list, or an associative list of sublists.  
  
## Sort Element and Sort Options

When using the Proc sorting instructions, you need to specify the data to sort (an entity or a list), and optionally, one or more elements to sort by. For each element, you can specify the sort options. Although the exact syntax of Proc statements and functions is different, the syntax for specifying the sort options is the same:

{ElementToSortBy: SortOrder Unique Type {; ElementToSortBy: SortOrder Unique Type} }

The ElementToSortBy and sort options are specified as a comma-separated or GOLD ; separated list. All sort options are optional. After the ElementToSortBy, they can be defined in any order. 

  * ElementToSortByentity field (sort and sort/e only), list item, or sublist item on which to sort. 

Table 2. Sort Options Sort Option |  Valid Values |  Meaning  
---|---|---  
Order |  ascending | A descending | D |  Sort order  
Unique |  unique | U |  Keep only unique items; discard duplicates. For more information, see [Removing Items with Duplicate Values](usingSortOptions_8A0D53FC563E4D239D50B3F7FD6A841D.html#concept_8A0D53FC563E4D239D50B3F7FD6A841D__example_9E37279808CAC8884C906D7CED5D45D7).  
Type |  |  Determines how sorting is performed by specifying the locale, case sensitivity, level, or data type. If not specified, the default is nlslocale.  
nlslocale | NLS |  Sort as a string using the value of $nlssortorder. If this is not set, the value of $nlslocale is used. If this is not set, a binary sort is performed. For more information, see [Sorting Based on Locale](localBasedSorting.md "You can sort data in Proc using several Proc statements and functions. The default sort order is determined by the data type of the data and the values of NLS settings.").  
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
  
For examples demonstrating how you can use the sort options to control sorting behavior, see Using Sort Options. For examples of list sorting, see Sorting Lists and Sublists.

**Subtopics**

  * Using Sort Options  
The following examples demonstrate how you can use the sort options to control sorting behavior.
  * Sorting Lists and Sublists  
The Proc commands sort/list, $sortlist, and $sortlistid enable you to sort all kinds of lists, including indexed lists (flat lists), associative lists (such as property lists and ValRep lists), and nested lists (such as those used in tree widgets). 
  * [Sorting Based on Locale](localBasedSorting.md)  
You can sort data in Proc using several Proc statements and functions. The default sort order is determined by the data type of the data and the values of NLS settings. 

**Related Information**  

[Lists and Sublists](Lists_of_items.md "A list is a group of related items homogeneous items collected into a single unit, the list. Every item in a list is assumed to have the same structure.")