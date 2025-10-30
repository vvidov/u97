[📋 Table of Contents](../toc.md)

---

# $componentinfo

Return information about a component instance. 

$componentinfo(InstName, TopicName)

## Parameters

  * InstNamename of the component instance; can be string, or a variable, function, or parameter, or indirect reference to a field, that evaluates to a string. 

  * TopicNamekeyword expressed as a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The topic name is not case-sensitive; you can use uppercase or lowercase letters, or any combination of these, to increase readability. Valid names are:

    * "VARIABLES"list component variables for the specified component instance 

    * "OUTERENTITIES"list the names of outer entities of the specified component instance

## Return Values

Returns a list as specified by the TopicName. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $componentinfo Value |  Error constant  |  Meaning   
---|---|---  
-1105  |  UPROCERR_INSTANCE  |  The instance name provided is not valid.  
-1110  |  UPROCERR_TOPIC  |  Topic name not known.   
  
## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

The following examples show how you can specify the instance name:

  * Null string: $componentinfo("","VARIABLES"), in which case the name of the current instance is used.

  * String that contains the name of an instance in the component pool: 

$componentinfo("MYINSTANCE","VARIABLES")

  * Variable , where $1 contains "MYINSTANCE":

$componentinfo($1,"VARIABLES").

  * Function, where $instancename is "MYINSTANCE": $componentinfo($instancename,"VARIABLES"). 

  * Parameter, where PARAM1 contains "MYINSTANCE": 

$componentinfo(PARAM1,"VARIABLES")

  * Indirect reference to a field, where the target field evaluates to a string that contains the name of a component instance:

$componentinfo(@$1,"VARIABLES"), where $1 contains "FLD1" and FLD1 contains "MYINSTANCE"

Table 2. History Version |  Change  
---|---  
9.4.01 |  Added "OUTERENTITIES" topic  

**Related Information**  

Component Instances

Related Component Entities