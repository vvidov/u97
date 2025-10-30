[📋 Table of Contents](../toc.md)

---

# $webinfo (SESSIONCOMMANDS)

Use the SESSIONCOMMANDS channel to invoke session management API calls.

$webinfo("SESSIONCOMMANDS"), CommandName, CommandParameters

## Parameters

  * CommandNamestring; one of:

    * ChangeSession

    * SetAttributes

    * DeleteAttributes

    * WrdActivate

  * CommandParametersone or more parameters for the command

## Description

Use the session management API to invalidate the current session and request a new session, optionally setting or deleting session attributes when doing so. This should only be required at critical points in the web application transaction, for example, after login and logoff, or before committing sensitive data. For more information, see APIs: Session Management.

Session attributes consist of an associative list of name-value pairs that are maintained by the WRD. Any application that can access the J2EE container (the servlet engine) can access the session attributes for the duration of the session. This can be useful if you are using, for example, a Java application instead of a Uniface component for authentication.

To examine session attributes in Uniface, you can use the retrieve the SESSIONATTRIBUTES property using $webinfo("WEBSERVERCONTEXT"). For more information, see $webinfo (WEBSERVERCONTEXT).

## Example: Setting Session Attributes

     ; Create a list of Session attributes and their values
    putitem/id vAttList, "DATA1", "New"
    putitem/id vAttList, "Data2", "Edit"
    
    ; Add the command and its parameters to the SESSIONCOMMANDS chanel of $webinfo
    putitem/id $webinfo ("SESSIONCOMMANDS"), "SetAttributes" , vAttList

Table 1. History Version |  Change  
---|---  
9.5.01 |  Introduced "SESSIONCOMMANDS"  

**Related Information**  

Session Management

Session Management for Web Applications

Session Fixation