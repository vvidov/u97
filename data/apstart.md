[📋 Table of Contents](../toc.md)

---

# apstart

Pass control of the application to the component manager.

apstart

## Return Values

The values returned in $status following apstart are: 

  * -1 if an error occurred. In this case, $procerror contains the exact error. 

  * Otherwise, the value returned by the last component or operation that ends. (It is not a good idea to return -1 from components or operations, since this situation cannot be distinguished from the statement occurring in an incorrect trigger.)

Table 1. Values of $procerror that are commonly returned by apstartValue | Error Constant | Meaning  
---|---|---  
1402  | <UPROCERR_STATEMENT> | Statement not allowed in this trigger. (The apstart statement is allowed only in the Application Execute trigger.)  
  
## Use

Allowed only in the Application Execute trigger of startup shells. 

## Description

The apstart is required in the Application Execute trigger of the startup shells of a Uniface Server. It is usually not required in the startup shells of other applications. (In prior versions, it was needed in the Application Execute trigger after activating a sequence of non-modal forms before allowing the user to take control of the application session. Since Uniface 8.3, Uniface automatically detects the activation of a sequence of non-modal forms and, after the last activate, passes control to the user.) 

The apstart statement allows the component manager to take control of the application, waiting for user input. It can be used only in the Application Execute trigger. 

The Application Execute trigger is typically used to start a number of non-modal forms before allowing the user to take control of the application session. If no forms are present in the component pool when apstart is encountered, the application terminates.