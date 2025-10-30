[📋 Table of Contents](../toc.md)

---

# upaddocc

Create an empty occurrence of an entity. 

long upaddocc (unsigned char* Entity, long Occnum);

## Parameters

  * Entityname of the entity. You can specify zero or an empty string to denote the current entity.

  * Occnumsequence number of the new occurrence. Specify -1 to append a new occurrence at the end of the current hitlist, or zero to insert the occurrence before the current occurrence. 

## Return Values

Table 1. Values Returned by upaddocc Value  |  Meaning   
---|---  
>0 |  The sequence number of the newly created occurrence.   
-1  |  The occurrence could not be created. Most likely causes: Occnum is out of range, or Entity  does not exist, or is not painted on the component.  
  
## Use

Library yrtl

## Description

upaddocc creates an occurrence of Entity with sequence number Occnum. The argument Entity contains the name of the entity in which the occurrence will be created. Specify zero or an empty string to denote the current entity. 

upaddocc is equivalent to the creocc Proc statement, where you can find more information about the rules for creating occurrences.

    #include <h3gl.h>
    EXPORT void ADDOCC ()
    {
    upaddocc(0, -1); /* Append occurrence to hitlist of current entity */
    }

**Related Information**  

updelocc

updisocc

upsetocc