[📋 Table of Contents](../toc.md)

---

# sort

Sort the occurrences in the hitlist for the specified entity. 

sort{/e} Entity, Field{:SortOptions}{;Field{:SortOptions }}

Syntax of SortOptions: {Order} {Unique} {Type}

## Switches

/eno meaning. sort and sort/e are synonymous.

## Parameters

  * Entityentity whose occurrences are to be sorted. If no entity is specified, the occurrences of the current entity are sorted.

  * Fieldname of the field to sort the data on. To sort using multiple fields and their sort options, specify them as Uniface list (GOLD ; separated) or as a comma-separated list

  * SortOptionsone or more options that specify the sort order, uniqueness, and NLS sorting rules. They can be defined in any order, separated by spaces. All sort options are optional, but If a field is specified without sort options, the data is sorted in ascending order. 

if no Field and no SortOptions are specified, the hitlist will be completed and no sorting will be done.

Table 1. Sort Options Sort Option |  Valid Values |  Meaning  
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
  
## Return Values

Table 2. Values returned by sort in $status Value  |  Meaning   
---|---  
>=0  |  The number of occurrences sorted.   
<0  |  An error occurred. $procerror contains the exact error.   
-1  |  An error occurred in SortSpecs, for example, the field specified is not on the active path.   
-2  |  An error occurred in EntityName, for example, the entity specified is not painted on the form.   
  
Table 3. Values commonly returned by $procerror following sort Value  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name, the entity is not painted on the component, or there is no active entity.   
-1126  |  <UPROCERR_PROPERTY> |  A property is not valid. An error occurred in SortSpecs. For example, the field specified is not on the active path.   
  
Table 4. Sort List Errors Commonly Returned in $procerrorError | Error Constant | Meaning  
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

Allowed in all Uniface component types.

## Description

The sort statement sorts the occurrences in the hitlist according to the specified criteria. Using sort causes the hitlist to be completed.

Sorting occurs along the active path starting with the specified entity. Consequently, you can sort on fields that are not contained in the specified entity, as long as these fields occur in subsequent nodes on the active path. For more information, see [Trigger Activation and the Active Path](Processing_the_active_path_IS.md "At any point when the structure editor is running, there is an active path which describes where the active data is. The active path determines the context of a structure editor function, which in turn determines the type of data validation trigger activated.").. Sorting is based on the first 8K of the field data and on a maximum of 32K of accumulated field data per occurrence.

By default, Uniface uses the data type of the specified sort field. Thus, a simple sort instruction (with no sort options), will sort a Numeric field in numerical order and a Date field according to its internal data format. When sorting String fields, the values of $nlssortorder and $nlslocale determine whether locale-based sorting rules are applied. For more information, see [Sorting Based on Locale](localBasedSorting.md "You can sort data in Proc using several Proc statements and functions. The default sort order is determined by the data type of the data and the values of NLS settings.").

For more information, see [Sorting Data in Proc](SortingListsAndHitlists.md "Uniface provides Proc instructions for sorting entity occurrences in hitlists and lists created in Proc. It is possible to perform multi-level sorting, enabling you to sort by several fields, each with its own sort criteria.").

## Example: Sorting Occurrences 

The following example sorts the occurrences of the entity PERSON in ascending order of family name, followed by first name:

     retrieve/e "PERSON.ORG"
    putitem/id vFields, "FAMILY_NAME:a"
    putitem/id vFields, "FIRST_NAME:a" 
    sort/e "PERSON.ORG", vFields

It is also possible to sort using a comma-separated list:

     retrieve/e "PERSON"
    sort/e "person.test", "FAMILY_NAME:a, FIRST_NAME:a"

Table 5. History Version |  Change  
---|---  
9.4.01 |  Additional sort options: Unique and Type.  Second parameter may specify a Uniface list instead of a comma-separated list.  

**Related Information**  

[Sorting Based on Locale](localBasedSorting.md "You can sort data in Proc using several Proc statements and functions. The default sort order is determined by the data type of the data and the values of NLS settings.")

[Sorting Data in Proc](SortingListsAndHitlists.md "Uniface provides Proc instructions for sorting entity occurrences in hitlists and lists created in Proc. It is possible to perform multi-level sorting, enabling you to sort by several fields, each with its own sort criteria.")

[$nlssortorder](nlssortorder.md "Set or return the current sequencing rules to apply when sorting strings in entities and lists, or reading occurrences from the hitlist.")