[📋 Table of Contents](../toc.md)

---

# Execute

Location for implementing the Exec operation, which is the default operation for the activate statement. 

Characteristic | Description  
---|---  
Trigger abbreviation| EXEC  
Default Proc| udefault.xml  
Default action|  In a form component, if no Proc code is present in this trigger, the structure editor behaves as if the trigger contains a simple edit statement. In a service or report component, if no Proc code is present in this trigger, the trigger returns to the component instance that issued the activate.  An implicit exit is performed to end the trigger.   
Return values|  The structure editor is not affected by the value of $status. The value in $status is available after the run or activate statement that started the component.   
  
## Trigger Activation

The Execute trigger is the first trigger in the default trigger activation sequence of a component session. It is activated in the following circumstances: 

  * When the Exec operation is started with an activate statement 

  * When a component is started with the run statement. 

## Description

The Proc code in this trigger performs the initialization of component-level values; for example, key values can be set and a retrieve statement used so that the user only sees a subset of the data. It can then start the structure editor for an interactive session (with either edit or display), perform batch processing, or print a report. 

## Interactive Processing with Forms

Forms and server pages provide the interactive part of a Uniface session; service and report components do not provide a screen display or allow user interaction. 

If you define Proc code for the Execute trigger, you should include an edit or display statement if you want the user to see the form. If neither of these is present and the Execute trigger is not empty, the form exits immediately after the last Proc statement in the trigger has executed, without displaying the form. 

Any statements after the edit or display statement are executed only if the Proc code in the component-level Quit or Accept triggers (whichever is used) ends with a value of 0 in $status. (The value of $status can be set explicitly or indirectly by way of the return statement.) If the form is exited using an exit or apexit statement, any Proc statements after the edit or display statement _are not executed_. 

## DSPs

In DSP components the default Proc code for the trigger contains a public web instruction, enabling the component to be activated from the browser. 

The Execute trigger of a DSP cannot contain a parameters block (params) because this would constitute a security risk for the application.

## Batch Processing

If you use a component for batch processing, you should place the Proc code for this in the Execute trigger. In a form, after the Proc code for batch processing has completed, it may be wise to start the structure editor using a display or edit statement. This allows the user to view the data set before committing the data with a ^STORE. This decision is up to the developer. 

## Printing

When defining the Proc code for a report using either a report or a form component, it is usual not to include an edit or display statement in the Execute trigger. Instead this trigger contains a print statement which initiates printing by retrieving data. 

It is quite common to set a retrieve profile in the Execute trigger of a form, and then use a retrieve statement so that the user is presented with a populated form. You can use a retrieve profile to select a subset of data; for example, to retrieve only those occurrences that a user is authorized to modify. For example: 

    ;trigger: Execute
    PKFIELD = "D*"
    retrieve
    edit

The example only lets the user retrieve data where the primary key field (in this example PKFIELD) starts with the letter D. It would be more sensible to pass parameters to the form with the activate statement. For example, the following activate statement in the calling component passes the value that has been placed in the $profile$ component variable to the component AnotherComponent: 

    activate "AnotherComponent".EXEC($profile$)

In the Execute trigger of the activated component: 

    ;trigger: Execute
    params
       string profile : IN
    endparams
    
    PKFIELD = profile
    retrieve
    edit

Use the variables statement to set up local variables for handling the processing in the Execute trigger. 

**Related Information**  

params

[Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.")

Quit