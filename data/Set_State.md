[📋 Table of Contents](../toc.md)

---

# Set State

Location for handling component-specific postprocessing.

Characteristic |  Description  
---|---  
Trigger abbreviation |  STST  
Default Proc |  For dynamic and static server pages: udefault.xml  
Default action |  If no Proc code is present in this trigger, there is no action.   
Return values |  The value of $status has no effect on the structure editor.   
Available on |  All components  
Trigger Activation |  The Set State trigger is activated after the requested operation is activated, and in a web environment, before the Pre Request trigger.   
  
## Description

The Set State trigger is typically used to handle post processing specific to the operation, such as storing the state of a transaction, and so on.

State management is especially significant in a Web environment, so default proc code is provided in the Set State trigger of dynamic and static server pages.

The relationship between the request and state triggers in a Web environment is shown in the following table: 

Table 1. Web-Specific Trigger Activation Sequence. 

Triggers are activated from left to right, depending on the <tt>$status</tt> returned by previous triggers.

Pre Request return status  |  Get State return status  |  Called Operation or Execute trigger  |  Set State  |  Post Request  |  WRD status   
---|---|---|---|---|---  
$status = -21  |  Not executed  |  Not executed  |  Not executed  |  Not executed  |  -21   
$status <0  |  Not executed  |  Not executed  |  Not executed  |  Not executed  |  0   
$status >= 0  |  $status = -21  |  Not executed  |  Not executed  |  Executed  |  -21   
$status >= 0  |  $status < 0  |  Not executed  |  Not executed  |  Executed  |  0   
$status >= 0  |  $status >= 0  |  Executed  |  Executed  |  Executed  |  0   
  
## Example: Set State for DSP

The default code of the DSP Set State trigger generates the initial page or a page updated, depending on the value of $webresponsetype. The following example shows a simplified version of this code (excluding the error handling.)

    selectcase $webresponsetype
    case "UPDATE"         ; Update page
      websave               ; Generate data
    
    case "FULLPAGE"       ; Initial page
      weblayout             ; Generate layout
      webdefinitions        ; Generate component definitions
      websave               ; Generate data
    endselectcase

## Example: Getting and Setting State with Cookies

The following example gets the Uniface cookie from the browser and places it in the $cookie$ component variable. The USERCONTEXT information is stored as an associative list in the format Variable=Value, where Variable is the name of a field or variable in the Server Page. The getlistitems/id statement reads the values contained in $cookie$ and distributes them accordingly: 

    ;trigger Get State
    $cookies$ = $webinfo("USERCONTEXT")
    getlistitems/id/component $cookies$

In the Set State trigger of the static server page, the following code updates the state information when the page completes. The Proc code in this example initializes a component variable $statelist$ with the names of the fields or variables containing the state information, then uses the putlistitems/id statement to populate the list in $statelist$ with the current values from the server page: 

    ;trigger Set State
    $statelist$ = "Variable1=;Variable2="
    putlistitems/id/component $statelist$
    $webinfo("USERCONTEXT") = $statelist$

If you put empty cookie data into the first item of USERCONTEXT, for instance, by using putitem $statelist$, 1, "", followed by $webinfo("USERCONTEXT") = $statelist$, Uniface substitutes a NULL identifier at the moment the empty cookie data is sent to the client. 

**Related Information**  

Execution Sequence of Triggers and Operations in Web Applications

[Post Request](Post_Request.md "Location for handling any global post processing.")

[Pre Request](Pre_Request.md "Trigger for handling generic processing that must be performed before activating a component operation in a web environment.")