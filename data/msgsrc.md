[📋 Table of Contents](../toc.md)

---

# $msgsrc

Return the name of the component instance that sent the message. 

$msgsrc

## Return Values

String identifying the component instance that sent the message, if the Asynchronous Interrupt trigger was activated by a postmessage statement. The string contains all the path information necessary to reply to the message. 

In addition, $msgid returns a nonempty string. If the Asynchronous Interrupt trigger was not activated by postmessage, $msgid returns an empty string (""). 

## Use

Allowed only in an Asynchronous Interrupt trigger of form, service, and report components. 

The following code could appear in the Asynchronous Interrupt trigger of a component: 

    postmessage $msgsrc, "MSG001", "Reply to sender: message received."

To handle messages that are incorrectly addressed, the following code could appear in the Asynchronous Interrupt trigger of the application. 

    postmessage $msgsrc, "MSG001", "Reply to sender: instance addressed is unknown"

**Related Information**  

postmessage

[$msgdata](msgdata.md "Return the message data.")

[$msgdst](msgdst.md "Return the name of the component instance to which a message was addressed.")

[$msgid](msgid.md "Return the message identifier for the message.")

[$msginfo](msginfo.md "Return the requested information about the latest message.")

Asynchronous Interrupt (Component)

Asynchronous Interrupt (Application)