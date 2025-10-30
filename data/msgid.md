[📋 Table of Contents](../toc.md)

---

# $msgid

Return the message identifier for the message. 

$msgid

## Return Values

Table 1. Values returned in $msgid Value  |  Meaning   
---|---  
"" | Empty string (""), if the asynchronous event was not sent by postmessage; $result indicates the source of the message.   
>0  | Message identifier, if the Asynchronous Interrupt trigger was activated by a postmessage statement; $result is "message".   
  
## Use

Allowed only in the Asynchronous Interrupt trigger of form components (and in service and report components that are not self-contained). 

## Example: Message Handling

The following example shows the Asynchronous Interrupt trigger for an application. The example assumes that an instance named ASYNC_HANDLER has already been created (probably in the Application Execute trigger as the application started). The instance ASYNC_HANDLER is an instance of a service that contains an operation to process each type of asynchronous interrupt that is expected in the application. 

    ; trigger: Asynchronous Interrupt of startup shell
    ; this msg was sent by postmessage
    ; return a confirmation
    ; this is a regular async interrupt
    
    if ( $result = "message" )
       putmess "%%$msgdst received from %%$msgsrc"
       putmess " message id =%%$msgid"
       putmess " message text=%%$msgdata"
       if ( $msgid != "Ack")
          postmessage $msgsrc, "Ack", "Acknowledging message %%$msgid"
       else
          if ( $msgid = "A" ) activate "ASYNC_HANDLER".A ($msgdata)
          if ( $msgid = "B" ) activate "ASYNC_HANDLER".B ($msgdata)
          ...
       endif
    else
      if ( $result = "Close" ) activate "ASYNC_HANDLER".CLOSE
      if ( $result = "Timeout" ) activate "ASYNC_HANDLER".TIMEOUT
      else
         putmess "%%$instancename received unexpected async message: %%$result"
    endif

**Related Information**  

postmessage

[$msgdata](msgdata.md "Return the message data.")

[$msgdst](msgdst.md "Return the name of the component instance to which a message was addressed.")

$msgsrc