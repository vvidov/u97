[📋 Table of Contents](../toc.md)

---

# $msginfo

Return the requested information about the latest message. 

$msginfo(Topic)

## Parameters

Topicvalid topic name; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The topic name is not case-sensitive; you can use uppercase or lowercase letters, or any combination of these to increase readability. 

## Return Values

Table 1. Values returned by $msginfo per Topic Topic |  Return value  
---|---  
DATA |  The message data associated with the message. For more information, see [$msgdata](msgdata.md "Return the message data.").   
DST |  Intended destination for message. For more information, see [$msgdst](msgdst.md "Return the name of the component instance to which a message was addressed.").   
ID |  The message ID associated with the message. For more information, see [$msgid](msgid.md "Return the message identifier for the message.").  
INSTANCENAME |  The name of the instance that sent the message. For more information, see [$instancename](instancename.md "Return the name of the current component instance.").  
INSTANCEPATH |  The path of the instance that sent the message. For more information, see [$instancepath](instancepath.md "Return the path with which the current instance is registered.").  
SRC |  Sender of message. For more information, see $msgsrc.  
  
## Use

Allowed only in the Asynchronous Interrupt trigger in form, service, and report components. 

## Description

The information returned in $msginfo is available using the individual functions $instancename, $instancepath, $msgdata, $msgdst, $msgid, and $msgsrc.

## Example: Using $msginfo

The following code could appear in the Asynchronous Interrupt trigger of a component: 

     postmessage $msginfo("SRC"),"MSG001", %\
    "Reply to sender: message received."

To handle messages that are incorrectly addressed, the following code could appear in the Asynchronous Interrupt trigger of the application: 

     postmessage $msginfo("SRC"), "MSG001", %\
    "Reply to sender: instance addressed is unknown"

**Related Information**  

postmessage

[$instancename](instancename.md "Return the name of the current component instance.")

[$instancepath](instancepath.md "Return the path with which the current instance is registered.")

[$msgdata](msgdata.md "Return the message data.")

[$msgdst](msgdst.md "Return the name of the component instance to which a message was addressed.")

[$msgid](msgid.md "Return the message identifier for the message.")

$msgsrc

Asynchronous Interrupt (Component)

Asynchronous Interrupt (Application)