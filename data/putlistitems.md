[📋 Table of Contents](../toc.md)

---

# putlistitems

Copy data from a specified source to the items of a list. 

Put one field from successive occurrences into list items: 

putlistitems List, Field

Put one or two fields from successive occurrences into list items: 

putlistitems/id List, {SourceValue}, SourceRepresentation

putlistitems/id List, SourceValue

Put fields of current occurrence into list items: 

putlistitems/occ{/modonly} List, Entity

Fill representation part of list items: 

putlistitems/id{/field | /component | /global} List

## Switches

  * /idcopy the contents of one or two fields from successive occurrences into the items of a list

  * /occcopy the names and contents of all fields of the specified component Entity into the items of an associative list

  * /modonlyloads the values from a field only if the field data has been modified.

  * /component, /field, /globalif the name of the value part of a list item does not include a dollar sign, the names are treated as the indicated source type

## Parameters

  * Listindexed or associative list

  * Field, SourceValue, SourceRepresentationliteral field name, or a string, variable, function, or parameter that evaluates to a string containing the name.

  * Entityentity from which a list is to be built. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the name.

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
0  | No data was copied to the list  
>0  | Number of the items copied  
  
## Use

putlistitems/id/global is allowed in form components (and in service and report components that are not self-contained). 

Other forms of putlistitems are allowed in form, service, and report components. 

## Description

The putlistitems statement copies items from the specified source and puts them in List. This statement can be used to put: 

  * The contents of the field Field from successive occurrences of its entity into items of an indexed list. 

  * The contents of the fields SourceValue and SourceRepresentation from successive occurrences of the current entity into the value and representation of items (ValRep) in an associative list. 

  * The names and contents of the fields in the field list of the named Entity into the value and representation of items in an associative list. 

  * The contents of a group of fields and variables (that are identified by the value part of each item in an associative list) into the corresponding representation of that item. 

## Copying from Successive Occurrences

When items are copied into a list from a field or pair of fields in successive occurrences of an entity, the first item of the list is copied from the current occurrence of the entity in the component and remaining items from the following occurrences of the entity in the component. The hitlist is completed if necessary. 

![Note icon](../images/note_icon.gif)Note:  To ensure that the entire set of occurrences in the component is being addressed, make the first occurrence the current occurrence. 

When copying data from successive occurrences, if one of the fields specified occurs in an entity that is painted as an up entity, then the nearest outer entity that is painted as a down entity is used to control the movement of data from occurrences. If both of the fields specified are painted as up entities, the nearest outer entity of the first field controls the movement. 

## No Switch Used to Build a New List

To copy the contents of a single field from successive occurrences into the items of a list, use putlistitems with no switch. Starting with an empty List, each item is copied from the field named by Field from successive occurrences in the component of its entity. 

The argument Field should be one of the following: 

  * The literal name of a field painted on the component. For example, INV_NBR. 

  * A string that evaluates to the name of a field. For example, "INV_NBR". 

  * A variable, function, or parameter that evaluates to a string that contains the name of a field. For example: 

    * $1, where $1 contains "INV_NBR". 

    * PARAM1, where PARAM1 contains "INV_NBR". 

    * $fieldname, where $fieldname contains "INV_NBR". 

If an unqualified field name is present, the current entity is used. (See Building a list from a field in successive occurrences, below.) 

## /id Used to Build a New List

To copy the contents of one or two fields from successive occurrences into the items of a list, use putlistitems with the /id switch and at least one of SourceValue and SourceRepresentation. The fields named by SourceValue and SourceRepresentation are used to build a new (associative) list in List. In this situation, if one of the switches /field, /component, or /global appears with /id, it is ignored. 

  * If both SourceValue and SourceRepresentation are present, items in an associative list are created by copying the item values from the contents of the field identified by SourceValue and the item representations from the contents of the field identified by SourceRepresentation in successive occurrences of the current entity. 

For example, consider a case where there are three occurrences of entity ENT in a component. Field FLD1 in the three occurrences contains 'day1', 'day2', and 'day3', while FLD2 contains 'Mon', 'Tue', and 'Wed'. The following statements build a list that contains those values and representations: 

setocc "ENT", 1

putlistitems/id $LIST$, FLD1, FLD2 ;$LIST$ is "day1=Mon ; day2=Tue ; day3=Wed"

  * If SourceValue is omitted, only the representations are copied. For example, if field FLD2 in three occurrences of entity ENT in a component contains 'Mon', 'Tue', and 'Wed', the following statements build a list that contains those representations: 

setocc "ENT", 1

putlistitems/id $LIST$,, FLD2 ;$LIST$ is "Mon ; Tue ; Wed"

Notice that the following statements have the same effect: 

setocc "ENT", 1

putlistitems $LIST$, FLD2 ;$LIST$ is "Mon ; Tue ; Wed"

  * If SourceRepresentation is omitted, only the values are copied. For example, if field FLD1 in three occurrences of entity ENT in a component contains 'day1', 'day2', and 'day3', the following statements build a list that contains those values: 

setocc "ENT", 1

putlistitems/id $LIST$, FLD1 ;$LIST$ is "day1= ; day2= ; day3="

## /occ Used to Build a New List

To build an associative list that contains the names and contents of all fields of the specified Entity that are defined in the field list for that entity in the current component, use putlistitems with the /occ switch. 

For more information about defining the field list for a component entity see the example titled _Building an associative list from fields in a named entity_ below.) 

The argument Entity should specify the entity from which a list is to be built as one of the following: 

  * A string that evaluates to the name of an entity. For example, "INVOICES". 

  * A variable, function, or parameter that evaluates to a string that contains the name of an entity. For example: 

    * $1, where $1 contains "INVOICES". 

    * PARAM1, where PARAM1 contains "INVOICES". 

    * $entname, where $entname contains "INVOICES". 

If the /modonly switch is used with the /occ switch, the values will only be loaded from a field if the field data has been modified (that is, if $fieldmod =1). Field IDs from fields that have not been modified are removed from the list. 

## /id to Update Representations of List Items

To update the representation part of items in an associative list, use putlistitems with the /id switch, a List name and no further arguments. The representation for each item is updated from the source specified in the value part of that item. The value part of a list item can contain the name of a field, a component variable, a global variable, or a general variable. For example: 

    NAME = "Frodo"
    $LOC_TOT$ = 14
    $$GLOB_TOT = 329
    $1 = -8
    $LIST$ = "NAME;$LOC_TOT$;$$GLOB_TOT;$1"
    putlistitems/id $LIST$ ;"NAME=Frodo;$LOC_TOT$=14;$$GLOB_TOT=329;$1=-8"

For each item in List, if the field or variable named by the value cannot be found, the associated representation remains unchanged. 

If the value part of a list item does not contain a dollar sign ($), the source is assumed to be a field unless one of the source switches /field, /component, or /global is specified. (You can use the switch /local as a synonym for /component.) In this situation, component variables are still the target for the putlistitems statement; local variables are not used). If one of these source switches is used, names that do not include a dollar sign are treated as the selected source type. (If a name includes a dollar sign, it is treated as the type specified.) 

In the following example, a field NAME, a component variable $NAME$, and a global variable $$NAME are all available, as well as a field TOTAL and a component variable $TOTAL$: 

    NAME = "Field"
    $NAME$ = "Component"
    $$NAME = "Global"
    TOTAL = 987.65
    $TOTAL$ = 123.45
    $LIST$ = "name;$total$"
    putlistitems/id $LIST$ ;$LIST$ is"NAME=Field;$TOTAL$=123.45"
    putlistitems/id/field $LIST$ ;$LIST$ is "NAME=Field;$TOTAL$=123.45"
    putlistitems/id/component $LIST$ ;$LIST$ is "NAME=Component;$TOTAL$=123.45"
    putlistitems/id/global $LIST$ ;$LIST$ is "NAME=Global;$TOTAL$=123.45"

Although it is usually good practice to include the dollar signs ($) that form part of the variable name in each list items value, these must be omitted to take advantage of the power of the source switches. 

Because the list argument is evaluated at run time, you should consider the following points when you create the component: 

  * The existence of the referenced objects (fields and variables) cannot be verified by the compiler

  * Any referenced fields cannot be included in an Automatic field list

Be sure that all the fields that will be referenced are included in the entity's field list (by using All Fields or a User-Defined field list) and that all the component and global variables are defined.

In the examples, the underlined semicolon ( ; ) represents the Uniface subfield separator (by default, GOLD ;).

## Example: Building a List from a Field in Successive Occurrences 

The current component contains three occurrences of the entity CALENDAR. The field DAY in these three occurrences contains 'Monday', 'Tuesday', and 'Wednesday'. The following example copies the contents of the field DAY from these occurrences into an indexed list contained in the component variable $LIST$: 

    ; make first occurrence of CALENDAR current
    ; $LIST$ is "Monday;Tuesday;Wednesday"
    
    setocc "CALENDAR", 1
    putlistitems $LIST$, DAY.CALENDAR

## Example: Filling an Associative List from Fields and Variables 

For each item in an associative list, the following example copies the representation of the item from the source identified by the value. The type of the source (that is, whether it is a field, component variable, or global variable) is derived from the value of the item. 

    $LIST$ = "day1;$day2$;$$day3;$9"
    day1 = "Mon"
    $day2$ = "Fri"
    $$day3 = "Wed"
    $9="Thu"
    putlistitems/id $LIST$
    ; $LIST$ is "day1=Mon;$day2$=Fri;$$day3=Wed;$9=Thu"

## Example: Filling an Associative List from Fields in the Current Occurrence 

For each item in an associative list, the following example copies the representation part of the item from the field (in the current entity) identified by the value of the item: 

    $LIST$ = "day1;day2;day3"
    day1 = "Sun"
    day2 = "Tue"
    day3 = "Wed"
    putlistitems/id/field $LIST$
    ; $LIST$ is "day1=Sun;day2=Tue;day3=Wed"

## Example: Filling an Associative List from Component Variables 

For each item in an associative list, the following example copies the representation part of the item from the component variable identified by the item value: 

    $LIST$ = "day1;$day2;day3"
    $day1$ = "Sun"
    $day2$ = "Tue"
    $day3$ = "Wed"
    putlistitems/id/component $LIST$
    ; $LIST$ is "day1=Sun;day2=Tue;day3=Wed"

## Example: Building an Associative List from a Pair of Fields in Successive Occurrences 

The current component contains three occurrences of the entity CALENDAR. The field NUM in these three occurrences contains 'd1', 'd2', and 'd3', while the field NAME contains 'Mon', 'Tue', and 'Wed'. The following example copies those values into an associative list contained in the component variable $LIST$: 

    setocc "CALENDAR", 1
    ; make first occurrence current
    putlistitems/id $LIST$, NUM.CALENDAR, NAME.CALENDAR
    ; $list$ is "d1=Mon;d2=Tue;d3=Wed"

## Example: Building an Associative List from Fields in a Named Entity 

If the entity WEEK is painted with three fields (DAY1, DAY2, and DAY3), the following example builds the value and representation of each list item from the names and contents of these fields: 

    DAY1.WEEK = "Mon"
    DAY2.WEEK = "Tue"
    DAY3.WEEK = "Wed"
    putlistitems/occ $LIST$,"WEEK"
    ; $LIST$ is "day1=Mon;day2=Tue;day3=Wed"

## Example: Copying Fields from One Occurrence to Another 

The following example copies the fields from the first occurrence of MYENT to a new occurrence. You can use this technique to create a 'copy corresponding' feature in your Proc code. 

    ; make first occurrence current
    ; put field values into the list
    ; create new occurrence
    ; put values into fields of new occ
    
    setocc "MYENT", 1
    putlistitems/occ $COPYFIELDS$, "MYENT"
    creocc "MYENT", -1
    getlistitems/occ $COPYFIELDS$ , "MYENT"

**Related Information**  

[List Handling in Proc](listHandling.md "Uniface provides Proc instructions that enable you to build lists, retrieve items from lists, and sort lists based on various criteria.")

setocc

[$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")

[$properties](properties.md "Return or set the current widget properties of a field.")

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")