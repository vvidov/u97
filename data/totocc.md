[📋 Table of Contents](../toc.md)

---

# $totocc

Return the number of occurrences of an entity in the component. 

$totocc {( Entity)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $totocc Value  |  Meaning   
---|---  
""  | An error occurred. $procerror contains the exact error.   
1  | Component is empty (1 empty occurrence in the component).  Entity does not exist or is not drawn on the component.   
>1  |  Number of occurrences in the component.   
  
Table 2. Values of $procerror Commonly Returned Following $totoccValue  | Error constant | Meaning  
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The following structure editor functions and statements affect the value of $totocc: 

  * ^ADD_OCC adds 1 to $totocc. 

  * ^INS_OCC adds 1 to $totocc. 

  * ^REM_OCC subtracts 1 from $totocc. 

  * read adds 1 to $totocc. 

  * discard reduces $totocc by the number of discarded occurrences. 

  * clear sets $totocc to 1. 

Activity on a form that displays a single occurrence of an entity affects the values returned by $totocc, $totdbocc, $curhits, and $hits. For example, after the form is started, the user enters a retrieve profile which matches exactly ten occurrences in the database. ^NEXT_OCC is used to scan through each of the retrieved occurrences, perhaps making changes. After the last occurrence is reached, a new occurrence is added and all changed occurrences are stored. 

The following table illustrates the differences between the values of $totocc, $totdbocc, $curhits, and $hits. 

Table 3. Sequence of Values for $totocc, $totdbocc, $curhits, and $hits  Activity  |  Value of $totocc  |  Value of $totdbocc  |  Value of $curhits  |  Value of $hits   
---|---|---|---|---  
Form starts.  |  1  |  0  |  0  |  0   
^RETRIEVE  |  1  |  1  |  -10  |  10   
^NEXT_OCC  |  2  |  2  |  -10  |  10   
^NEXT_OCC  |  3  |  3  |  -10  |  10   
...   
^NEXT_OCC  |  9  |  9  |  -10  |  10   
^NEXT_OCC  |  10  |  10  |  -10  |  10   
^NEXT_OCC  |  10  |  10  |  10  |  10   
Last occurrence message appears.   
^ADD_OCC  |  11  |  10  |  10  |  10   
^STORE  |  11  |  11  |  11  |  11   
  
## Example: Calculating Entered but Unstored Occurrences 

In the following example, the number of occurrences in the component is compared with the number of occurrences in the database. If there are more occurrences in the component, the Proc code assumes that occurrences have been added to the component structure. The number of database occurrences is subtracted from the number of component occurrences, and the result is inserted into a message sent to the user: 

    ; Detail trigger
    if ($totocc > $totdbocc)
       $1 = ($totocc - $totdbocc)
       message "%%$1 customer(s)%%% have been added"
    endif

**Related Information**  

[$curhits](curhits.md "Return the number of occurrences currently in the hitlist.")

[$curocc](curocc.md "Return the sequence number of the current occurrence in the hitlist.")

[$hits](hits.md "Return the number of occurrences in the hitlist.")

[$totdbocc](totdbocc.md "Return the number of occurrences of the entity that have been retrieved from a database.")