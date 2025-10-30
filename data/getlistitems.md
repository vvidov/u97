[📋 Table of Contents](../toc.md)

---

# getlistitems

Copy items from a list into a field or variable. 

Fill one field in successive occurrences from list items: 

getlistitems List, Field

Fill one or two fields in successive occurrences from list items: 

getlistitems/id List, {TargetValue}, TargetRepresentation

getlistitems/id List, TargetValue

Fill fields of current occurrence from list items: 

getlistitems/occ{/init} List, Entity

Fill targets from representation part of list items: 

getlistitems/id{/field | /component | /global} List

## Switches

  * /idcopies items from an associative list into one or two fields in successive occurrences

  * /occcopies the representation of items in an associative list into the field

  * /initsets the value of the target field in a non-database occurrence without locking the occurrence or changing the status of $fieldmod, $occmod, $occdbmod, $formmod, $instancemod, or $instancedbmod.

  * /fieldcopies the representation of items in an associative list to a field

  * /componentcopies the representation of items in an associative list to a component variable

  * /globalcopies the representation of items in an associative list to a global variable

## Parameters

  * Listsource list of the item to be copied; can be string, or field (or indirect reference to a field), variable, or a function that evaluates to a string. 

  * Fieldfield painted on the component; can be a literal name, or a string, variable, function, or parameter that evaluates to the name.

  * TargetValuevalue in an associative list

  * TargetRepresentationvalue representation in an association list

  * Entityentity where fields of an occurrence are to be filled. Can be a string, or a field, variable, function, or parameter that evaluates to a string. 

## Return Values

Table 1. Values returned in $status Value |  Description  
---|---  
0 |  No items were copied.   
>0 |  Number of the items copied.  
  
## Use

Allowed in all Uniface component types.

However, getlistitems/id/global cannot be used in self-contained service and report components. 

## Description

The getlistitems statement gets items from List and copies them to the specified destination. Use it to get and copy: 

  * The contents of items in an indexed list to the field Field in successive occurrences of its entity. 

  * The value and representation (ValRep) of items in an associative list into the fields TargetValue and TargetRepresentation in successive occurrences of the current entity. 

  * The representation of items in an associative list into the fields of the named Entity that are identified by the associated value of each item. 

  * The representation of items in an associative list into the fields, and variables that are identified by the associated value of each item. 

For more information, see Lists and Sublists. 

## Copying to Successive Occurrences

When items are copied from a list into a field or pair of fields in successive occurrences of an entity, the first list item is copied into the current occurrence and _new occurrences_ are created for the subsequent items. 

When copying data into successive occurrences, if one of the specified fields occurs in an entity that is painted as an up entity, then the nearest outer entity that is painted as a down entity is used to control the movement of data into occurrences. If both of the fields specified are painted as up entities, the nearest outer entity of the first field controls the movement. 

## Filling One Field in Successive Occurrences

To copy items from an indexed list to a single field in successive occurrences, use getlistitems with no switch. Each item is copied to the indicated field in successive occurrences of its entity. If an unqualified field name is used, the current entity is used. The entire item is copied to Field, even if the item is structured like an associative list item. 

## Filling One or Two Fields From Associative Lists

To copy list items into one or two fields in successive occurrences, use getlistitems with the /id switch and at least one of TargetValue and TargetRepresentation. 

  * If both TargetValue and TargetRepresentation are present, for each item in the associative list, the value part of the item is copied to the field TargetValue and the representation part is copied to the field TargetRepresentation in successive occurrences. 

  * If TargetValue is omitted, only the representations are copied. 

  * If TargetRepresentation is omitted, only the values are copied. 

![Note icon](../images/note_icon.gif)Note: If one of the switches /field, /component, or /global appears with /id, it is ignored.

## Copying Representations of List items Into Targets

To copy the representation part of each item in an associative list into the target specified by the value part of that item, use getlistitems with the /id switch, a List name, and no further arguments. The value part of the item can contain the name of a field, a component variable, a global variable, or a general variable. For example: 

     $LIST$ = "NAME=Frodo;$LOC_TOT$=14;$$GLOB_TOT=329;$1=-8"
    getlistitems/id $LIST$

After these statements have been executed, the field NAME contains 'Frodo', the component variable $LOC_TOT$ contains 14, the global variable $$GLOB_TOT contains 329 and the general variable $1 contains -8. 

For each item, if the field or variable named by the value cannot be found, no action is taken. 

If the value part of a list item does not contain a dollar sign ($), the target is assumed to be a field unless one of the target switches /field, /component, or /global is present. 

![Note icon](../images/note_icon.gif)Note: You can use the switch /local as a synonym for /component. In this case, component variables are still the source for the getlistitems statement; local variables are not used.

If one of these target switches is specified, names that do not include a dollar sign are treated as the specified target type. (If a name includes a dollar sign, it is treated as the type indicated.) In the following example, a field NAME, a component variable $NAME$ and a global variable $$NAME are all available, as well as a field TOTAL and a component variable $TOTAL$: 

     NAME = ""
    $NAME$ = ""
    $$NAME = ""
    TOTAL = 0
    $TOTAL$ = 0
    $LIST$ = "NAME=Frodo;$TOTAL$=123.45"
    getlistitems/id $LIST$     ;NAME is Frodo, $TOTAL$ Is 123.45, TOTAL Is
    0
    getlistitems/id/field $LIST$   ;NAME is Frodo, $TOTAL$ Is 123.45, TOTAL Is 0
    getlistitems/id/component $LIST$ ;$NAME$ is Frodo, $TOTAL$ Is 123.45, TOTAL Is 0
    getlistitems/id/global $LIST$   ;$$NAME is Frodo, $TOTAL$ Is 123.45,
    TOTAL Is 0

Although it is usually good practice to include the dollar signs ($) that form part of the variable name in each list item's value, these must be omitted to take advantage of the power of the target switches. 

Because the list argument is evaluated at run time, you should consider the following points when you create the component: 

  * The existence of the referenced objects (fields and variables) cannot be verified by the compiler

  * Any referenced fields cannot be included in an Automatic field list

Be sure that all the fields that will be referenced are included in the entity's field list (by using All Fields or a User-Defined field list) and that all the component and global variables are defined.

## Filling Fields in an Entity

To copy the representation of each item in an associative list into the field (in the current occurrence of the specified Entity) that is identified by the associated value, use getlistitems with the /occ switch. If a field is not available in the component, the item is not copied. Specifying Entity makes it possible to identify the entity uniquely in case of duplicate field names. 

## Example: Using getlistitems

In the examples, an underlined semicolon ( ; ) represents the Uniface subfield separator (by default, GOLD ;) and an underlined exclamation point ( ! ) represents the retrieve profile character for logical NOT (GOLD !). 

Filling a Field in Successive Occurrences

The following example copies the three items of an indexed list into the field DAY in the current occurrence and two added occurrences of the entity CALENDAR: 

     $LIST$ = "Monday;Tuesday;Wednesday"
    setocc "CALENDAR", 1    ; Make first occurrence current
    getlistitems $LIST$, DAY.CALENDAR
    ; DAY of current occurrence is "Monday"
    ; DAY of 1st added occurrence is "Tuesday"
    ; DAY of 2nd added occurrence is "Wednesday"

Filling a Pair of Fields in Successive Occurrences 

The following example copies the three items of an associative list into the fields NUM and NAME in the current occurrence and two added occurrences of the entity CALENDAR. The associated parts of the ValRep of each item are placed in the fields NUM and NAME. 

     $LIST$ = "d1=Mon;d2=Tue;d3=Wed"
    setocc "CALENDAR", 1   ; Make first occurrence current
    getlistitems/id $LIST$, NUM.CALENDAR, NAME.CALENDAR
    ; NUM is "d1" and NAME is "Mon" of current occ
    ; NUM is "d2" and NAME is "Tue" of added occ
    ; NUM is "d3" and NAME is "Wed" of added occ

Filling Fields in the Current Occurrence 

For each item in an associative list, the following example copies the representation part of the item into the field (in the current entity) identified by the value part of the item: 

     $LIST$ = "day1=Mon;day2=Tue;day3=Wed"
    getlistitems/id/field $LIST$
    ; copies "Mon" to field DAY1
    ; copies "Tue" to field DAY2
    ; copies "Wed" to field DAY3

Filling Component Variables 

For each item in an associative list, the following example copies the representation part of the item into the component variable identified by the value part of the item: 

     $LIST$ = "day1=Mon;day2=Tue;day3=Wed"
    getlistitems/id/component $LIST$
    ; copies "Mon" to component variable $DAY1$
    ; copies "Tue" to component variable $DAY2$
    ; copies "Wed" to component variable $DAY3$

Filling Global Variables 

For each item in an associative list, the following example copies the representation part of the item into the global variable identified by the value part of the item: 

    $LIST$ = "day1=Mon;day2=Tue;day3=Wed"
    getlistitems/id/global $LIST$
    ; copies "Mon" to global variable $$DAY1
    ; copies "Tue" to global variable $$DAY2
    ; copies "Wed" to global variable $$DAY3

Filling Fields and Variables

For each item in an associative list, the following example copies the representation part of the item into the target identified by the value part of the item. The type of the target (that is, whether it is a field or variable) is derived from the value of the item. 

     $LIST$ = "day1=Mon;$day2$=Tue;$$day3=Wed";$9=Thu
    getlistitems/id $LIST$
    ; copies "Mon" to the field DAY1
    ; copies "Tue" to component variable $DAY2$
    ; copies "Wed" to global variable $$DAY3
    ; copies "Thu" to general variable $9

Filling Fields in a Named Entity

For each item in an associative list, the following example copies the representation part of the item into the field (of entity WEEK) identified by the value part of the item. Notice that this is similar to the first example above using the /field switch, except that the target entity name is specified with the getlistitems/occ statement. 

     $LIST$ = "day1=Mon;day2=Tue;day3=Wed"
    getlistitems/occ $LIST$, "WEEK"
    ; copies "Mon" to the field DAY1.WEEK
    ; copies "Tue" to the field DAY2.WEEK
    ; copies "Wed" to the field DAY3.WEEK

**Related Information**  

List Handling in Proc

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")

setocc