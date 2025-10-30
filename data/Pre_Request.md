[📋 Table of Contents](../toc.md)

---

# Pre Request

Trigger for handling generic processing that must be performed before activating a component operation in a web environment. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  PREP  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| 

  * If the trigger returns -21 in $status, the requested operation is not activated and the WRD will respond with a Authorization failure.
  * If the trigger returns less then zero in $status, the requested operation is not activated. The WRD will not respond with a specific error.
  * If the trigger returns a positive value in $status, the Get State trigger is activated, followed by the requested operation.

## Trigger Activation

This trigger is only activated when it is defined in the application shell of a Uniface Web Application Server. The Pre Request trigger is activated before the Get State trigger and activation of the requested operation.

## Description

The Pre Request trigger allows global pre-processing to be centralized in a single trigger. Generic Proc code should be placed in this trigger, rather than duplicated in each component. Typical uses of this trigger include environment verification, such as checking user rights or permissions, log file or audit file record keeping. 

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
  
## Default Proc

By default, the Pre Request trigger contains the following comments: 

     ; WRD-level user authentication for web applications:
    ; Select one of the following methods to authenticate the user:
    ; - Check $user and $password against the operating system or user administration system.
    ; - Check $user against the LDAP driver.
    ; - Verify $user against an internal table of authorized users.
    ;
    ; Use this startup shell in stead of the usys:urouter.aps.
    ; Insert your code...
    ; if ($status < 0)
    ; return (-21) ; Authorization failure.
    ; endif

**Related Information**  

Execution Sequence of Triggers and Operations in Web Applications

[Get State](Get_State.md "Location for handling component-specific preprocessing.")

[Post Request](Post_Request.md "Location for handling any global post processing.")

Set State