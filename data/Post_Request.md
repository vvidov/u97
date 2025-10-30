[📋 Table of Contents](../toc.md)

---

# Post Request

Location for handling any global post processing.

Characteristic | Description  
---|---  
Trigger abbreviation| PSTP  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  Setting $status has no effect on subsequent trigger processing.   
  
## Trigger Activation

The Post Request trigger is activated in a web environment after activation of the requested operation and the Set State trigger.

## Description

The Post Request trigger handles any global post processing that needs to be performed. Note that it is only activated if the Pre Request trigger returns a positive value in $status. The advantage of using the Post Request trigger is that generic processing can be centralized in a single trigger, rather than being duplicated in all the components. Typical tasks that could be performed in this trigger include using a close Proc statement to close the connection with any open databases, appending log records to a log file, or writing the contents of the message frame to the $webinfo output buffer to aid program debugging. 

The relationship between the request and state triggers in a web environment is shown in the following table: 

Table 1. Web-Specific Trigger Activation Sequence. 

Triggers are activated from left to right, depending on the <tt>$status</tt> returned by previous triggers.

Pre Request return status  |  Get State return status  |  Called Operation or Execute trigger  |  Set State  |  Post Request  |  WRD status   
---|---|---|---|---|---  
$status = -21  |  Not executed  |  Not executed  |  Not executed  |  Not executed  |  -21   
$status <0  |  Not executed  |  Not executed  |  Not executed  |  Not executed  |  0   
$status >= 0  |  $status = -21  |  Not executed  |  Not executed  |  Executed  |  -21   
$status >= 0  |  $status < 0  |  Not executed  |  Not executed  |  Executed  |  0   
$status >= 0  |  $status >= 0  |  Executed  |  Executed  |  Executed  |  0   

**Related Information**  

Execution Sequence of Triggers and Operations in Web Applications

[Get State](Get_State.md "Location for handling component-specific preprocessing.")

Pre Request

Set State