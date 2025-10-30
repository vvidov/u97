[📋 Table of Contents](../toc.md)

---

# $putmess

Return or set the contents of the message frame. 

$putmess {= String} 

## Parameters

Stringstring containing the message content, or a null string (""). 

  * If String is assigned, the message frame is cleared and set to contain the contents of String. 

  * If a null string is assigned, the message frame is cleared. 

  * If omitted, the message frame is not cleared.

## Return Values

  * Contents of the message frame. 

  * Empty string (""), if the message frame has been cleared.

## Use

Allowed in forms and server pages, and in service and report components that are not self-contained. 

## Description

What you can do with the contents of the message frame depends on the environment of the running component, for example:

  * In a component running locally, you can use $putmess output as you see fit 

  * In a remote component (that is, a service or report running on an Application Server, exclusive or shared), the Application Server will redirect the contents of the component's message frame to the server's logfile (see the assignment setting $PUTMESS_LOG_FILE). 

This is _not_ the case for a Database Server or File Server, which return server messages back to the client.

  * You can also return $putmess to the client as an OUT parameter from a remote component, as shown in the example.

## Using $putmess in Server Pages

In a server page, $putmess inserts the content of the message frame into the generated HTML page. This is done by specifying the function type in the <X_SUBST> tag in the following way: 

<PRE><X-SUBST type=function name=$putmess> </X-SUBST></PRE>

In a Web application, $putmess also contains trace information from the debug statement, if specified in the application. 

## Example: Assigning Message Frame Contents to Variable 

The following example, from a component running locally, assigns the content of the message frame to the global variable RETRIEVEDETAILS. 

    ; Retrieve trigger
    retrieve
    if ($status < 0)
      message $text(1762) ;error
    endif
    $$RETRIEVEDETAILS = $putmess

## Example: Returning Message Frame Contents as a Parameter

The following example, from a service component running remotely, assigns the content of the message frame to an output parameter for processing by the client. 

    ; Operations trigger of service component SVC1
    operation TEST_RETRIEVE
    params
       string pKey : IN
       string pPutmess : OUT
    endparams
    clrmess
    putmess "Start of service <$componentname>"
    CUST_ID/init = pKey
    retrieve
    if ($status < 0)
       putmess " Retrieve failed"
       putmess " $procerror = %%$procerror"
       putmess " %%$procerrorcontext"
    endif
    putmess "End of service <$componentname>"
    pPutmess = $putmess
    end

**Related Information**  

$PUTMESS_LOG_FILE

clrmess

[putmess](putmess.md "Append text to the message frame.")