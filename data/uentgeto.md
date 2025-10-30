[📋 Table of Contents](../toc.md)

---

# uentgeto

Return the current occurrence number within an entity parameter.

long uentgeto (UHACT hEnt, long* occNr);

## Parameters

  * hEnthandle to the entity parameter

  * occNrcurrent occurrence number (Output)

## Return Values

Table 1. Values Returned by uentgetoValue | Meaning  
---|---  
0 | Success. The occurrence was made current.  
-66 | Occurrence handle specified instead of entity handle   
-165 | The supplied handle is not valid.  
-1203 | The occurrence number is out of range.  
  
## Use

Library ucall

## Description

uentgeto returns (by reference) the current occurrence number within the specified entity parameter. Because you will usually make occurrences explicitly current by calling uentseto, there will usually be no need to call uentgeto to query the current occurrence number.

The following code fragment gets the current occurrence number:

    long occNum;
    UHACT hEnt;
    
    /* get entity handle here */
    uentgeto(hEnt, &occNum);

**Related Information**  

uentseto