[📋 Table of Contents](../toc.md)

---

# USYSSTAT

USYSSTAT is a Uniface component that provides operations from managing component state. 

## Description

USYSSTAT is part of Uniface's mechanism for managing state in temporary tables. The USYSSTAT component stores the following state information into the temporary table USTATE: 

  * uSessionId (PK)session ID; it can be obtained by retrieving the value of SESSION in $webinfo("webservercontext").

  * uInstanceName (PK)instance ID, you can get it using $instancename.

  * UComponentVariablesGOLD-separated list of packed component variables 

![Note icon](../images/note_icon.gif)Note: The definitions of the USTATE table are contained in the umeta.xml file.

## Operations

  * SETSTATEwrites information to the database table USTATE 

  * GETSTATEretrieves information to the database table USTATE 

  * DELETESTATEdeletes state information of a session

  * CLEANUPSTATEfor bulk maintenance to clean up outdated records in USTATE 

**Subtopics**

  * [GetState](GetState.md)  
Retrieves information to the USTATE table. 
  * [SetState](SetState.md)  
Writes state information to the USTATE table.
  * [DeleteState](DeleteState.md)  
Delete the specified occurrence in the USTATE table.
  * [CleanUpState](CleanUpState.md)  
Remove all state information from USTATE, prior to a specified date.