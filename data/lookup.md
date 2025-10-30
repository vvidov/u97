[📋 Table of Contents](../toc.md)

---

# lookup

Count the number of occurrences that match the current profile. 

lookup

## Return Values

Table 1. Values returned by lookup in $status  Value  |  Meaning   
---|---  
>=0  |  Number of hits that match the profile.   
-1  |  Record not found: end of file encountered.   
-2  |  Occurrence not found: table is empty. (The table or file has no occurrences.)   
-3  |  Exceptional I/O error (hardware or software).   
-4  |  Open request for table or file failed. The table or file is not painted, or it does not exist.   
-15  |  Uniface network error.   
-16  |  Network error: unknown.   
  
Table 2. Values commonly returned by $procerror following lookup Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
  
## Use

Allowed in all Uniface component types.

## Description

The lookup statement checks the database for an occurrence of the current entity with the primary key values of the current occurrence. If the complete primary key is not available, all field values are used. The number of hits that match this profile is returned in $status. No data is transported and the Read trigger is not activated. If you want to find the total number of occurrences in the database of an entity, use clear before you use lookup. 

![Note icon](../images/note_icon.gif)Note:  A retrieve/o may be faster than a lookup statement, and it also checks data in the component. 

The following example uses the lookup statement to check if a record with the number entered by the user already exists. The example assumes that INVOICE_NUMBER is a primary key. 

    ; trigger: Leave Field
    ; field : INVOICE_NUMBER
    ; if another record already has this number
    ; prevent user from leaving field
    
    lookup
    if ($status > 0)
       message "No! This number has been used before!"
       return (-1)
    else
       message "I/O error %%$status"
    endif

**Related Information**  

[$hits](hits.md "Return the number of occurrences in the hitlist.")

[clear](clear.md "Clear data from the component or entity.")

read

retrieve/o

selectdb