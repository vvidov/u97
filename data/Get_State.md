[📋 Table of Contents](../toc.md)

---

# Get State

Location for handling component-specific preprocessing.

Characteristic |  Description  
---|---  
Trigger abbreviation |  GTST  
Default Proc |  For dynamic and static server pages: udefault.xml  
Default action |  If no Proc code is present in this trigger, there is no action.   
Return values |  The trigger returns values in $status:

  * >=0the requested operation is activated.
  * < 0the requested operation and the Set State trigger are not activated. The WRD will not respond with a specific error.
  * -21the requested operation and the Set State trigger are not activated. The WRD will respond with a Authorization failure.

In a web environment, the Post Request trigger is always activated, regardless of the value returned by the Get State trigger in $status.  
Available on |  All components.   
Trigger activation |  The Get State trigger is activated before the requested operation is activated, and in a web environment, after the Pre Request trigger..   
  
## Description

The Get State trigger is typically used to handle preprocessing specific to the operation, such as recreating the state of a transaction. Although it is required in web applications, it can also be used in other components to handle preprocessing that is specific to the component.

## Get State in Server Pages

Default Proc is provided for dynamic and static server pages, which enables you to tailor component behavior based on the state management options you use. 

In a Web environment, it can mean reading cookie data or information stored in a database. For example, of the state information is no longer current, further processing can be terminated by returning a non-zero value in $status. 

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

Post Request

Pre Request

Set State