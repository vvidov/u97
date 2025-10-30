[📋 Table of Contents](../toc.md)

---

# $processinfo

Returns information about a process. The returned information depends on the operating system.

$processinfo (Topic {, ProcessId} )

## Parameters

  * Topicstring specifying the information requested; one of:

Topic  |  Platform  |  Explanation   
---|---|---  
pid |  All  |  Process ID of the current process   
user |  All  |  OS user name of the current process   
host |  Windows  |  Machine name (without domain) of the current process   
heapsize |  Windows and Solaris  |  Memory heap used by the current process  
stacksize |  Solaris  |  Memory stack size of the current process  
  
  * ProcessId (Solaris only)process ID for which information is requested; if left empty or unspecified, information about the current process is returned. 

## Return Values

Returns the string value associated with the topic.

Table 1. Values of $procerror Commonly Returned by $processinfo Value |  Meaning   
---|---  
0 |  Success  
-2 |  Requested information is not available   
-3 |  An error occurred while getting the information   
-1118 |  topic is not supported on this platform or not recognised at all  
  
## Use

All components

     vPid = $processinfo("pid")

You can use $processinfo in combination with $proc_tracing_addition to monitor memory usage.

     $proc_tracing_addition = "Process: %%$processinfo("pid")"