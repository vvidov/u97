[📋 Table of Contents](../toc.md)

---

# $rettype

Return the retrieval mode of the outermost entity. 

$rettype

## Return Values

Table 1. Values returned by $rettype Trigger  |  Value  |  Meaning   
---|---|---  
|  "" |  An error occurred. $procerror contains a negative value that identifies the exact error.  
Add/Insert Occurrence  |  65  |  Add occurrence   
73  |  Insert occurrence   
Read  |  43 |  Retrieve additional occurrences (retrieve/a)  
58 |  Retrieve one additional occurrence (retrieve/x)   
78  |  Next occurrence   
82  |  Retrieve   
84 |  Reconnect (reconnect and retrieve/reconnect)  
110  |  Retrieve sequential   
  
Table 2. Values of $procerror Commonly Returned Following $rettype Value  |  Error constant  |  Meaning   
---|---|---  
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. For example, $rettype was encountered outside the Add/Insert Occurrence and Read triggers.   
  
## Use

Allowed in all Uniface component types.

## Description

The function $rettype returns the retrieval mode of the outermost entity. It should be used only in the Add/Insert Occurrence or the Read trigger. 

The following events set $rettype: 

  * ^ADD_OCC 

  * ^INS_OCC 

  * read

## Example: Imitating Uniface Default Behavior

You can use retrieval mode values to mimic the default behavior of Uniface, and add additional code to set default values for fields in the created occurrence. 

     ; Add/Insert Occurrence trigger
    
    if ($rettype = 65)
       creocc "INVOICE", $curocc + 1
    else
       creocc "INVOICE", $curocc - 1
    endif
    numgen "INV_COUNT", 1, $variation
    INV_NUM/init = $result

**Related Information**  

Add/Insert Occurrence

Read

retrieve

reconnect

read