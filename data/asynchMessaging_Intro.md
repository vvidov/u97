[📋 Table of Contents](../toc.md)

---

# Inter-Component Messaging

To communicate with each other asynchronously, Uniface components can send asynchronous messages (often known as postmessages). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.

Postmessages can be sent in several ways: 

  * In Proc, using the postmessage Proc statement. For more information, see postmessage.

  * In a 3GL component, using the API function upostmessage(). For more information, see upostmessage.

  * On Windows, using the Message API Utility (umsgutil.exe), which encapsulates the 3GL function. For more information, see Message API Utility.

![Note icon](../images/note_icon.gif)Note: Parameters in the postmessage and the upostmessage() are similar but not the same, and different elements are mandatory. 

## Dispatching Postmessages

The way that postmessages are dispatched depends on where the sending and receiving components are running. 

When the message is sent by a component instance running in a client application:

  * If the receiving component is in the same process, the message is placed in the Uniface message queue and delivered to that component when the Proc module or keystrokes are finished.

  * If the receiving component is running in a _different_ application or process, the message is first sent to the Uniface Router, which then dispatches it to the specified target application. 

Communication is always asynchronous, regardless of whether the messages are handled in-process or by the Uniface Router. 

When the postmessage is sent from a component running in a Uniface Server:

  * If the receiving component is running in the same userver process, the message is converted to a synchronous send message. 1

  * If the receiving component is running in a different client or server process, the message is sent via the Uniface Router, just as it is when the sending component is running in a client application.

For messages handled by the Uniface Router, the target application or Uniface Server must be registered with the Uniface Router (see Registering with the Uniface Router). If not, the messages are queued in the Uniface Router until the application does register and are then delivered. The Uniface Router does not start a Uniface Server process to receive a message. If the Uniface Router is stopped before the application registers, the messages are discarded and lost.

![Note icon](../images/note_icon.gif)Note: Exclusive servers are not registered with the Uniface Router, so they cannot receive postmessages. 

The target application is identified by a combination of user name and UST. For Uniface clients, the combination of user name and UST is unique. For shared servers, a UST represents a group of servers, so ensure that the combination is also unique, otherwise the message may go to the wrong server. A simple way to ensure this is to specify /max=1 in the UST definition in the Uniface Router's assignment file. For more information, see /max.

## Receiving Postmessages

When the message is received by the target application, an Asynchronous Interrupt trigger is fired: 

  * If the Asynchronous Interrupt trigger of the component contains Proc code, this trigger is activated. 

  * If the component-level trigger is empty, or if the specified target instance is not found, the Asynchronous Interrupt trigger of the application (as defined in the instance path) is activated. 

  * If the application-level trigger is empty, there is no further action.

The sending instance does not automatically receive an acknowledgment that the message has been received. If this is desired, it must be explicitly programmed in the Asynchronous Interrupt trigger.

For more information, see Asynchronous Interrupt (Component) and Asynchronous Interrupt (Application).

## Registering with the Uniface Router

Components in different applications or running on a remote server, are identified by both the instance path and the instance name. The receiving application process must be registered with the Uniface Router, which handles message transport. 

Uniface clients that wish to receive messages from remote processes, must register explicitly with the Uniface Router. Uniface Servers that are started manually must also register with the Uniface Router.

A client or server process can be registered with the Uniface Router in several ways:

  * Using the /dnp or /ust command line switches, or both.

  * Using the $DNP path in the [PATHS] section of the client assignment file.

  * Defining the UST of a Uniface Server in the [SERVERS] section of the Uniface Router assignment file. 

The Uniface Router can automatically start these servers and when it does, it appends the /dnp switch. The Uniface Server registers with the Uniface Router to let it know that the startup was successful, that it is available to handle client requests, and that it can receive postmessages. 

For more information, see Registering Clients with the Uniface Router and Configuring the Uniface Router.

## Configuring the Uniface Uniface Router for Postmessages

The Uniface Router is responsible for transporting asynchronous messages between Uniface components. For each message arriving at the Uniface Router, it makes a new TCP connection and a new thread to handle that connection.

The default delivery mechanism in the Uniface Router assumes that a message can be forwarded to an application right away, so the resources used by the connection and handling thread are quickly released. Sometimes messages cannot be immediately dispatched, perhaps because the target server is busy for a long time and cannot read its TCP connection. In this case, the Uniface Router may run out of system resources and not be able to start new threads to handle incoming connections. 

For such situations, it may be appropriate to use the $USE_PMQ assignment setting, causing the Uniface Router to create a queue for each target application. Messages are deposited in the queue and the connection and handling thread are quickly released. Messages are then forwarded from the queue to the target application at the rate that it can read them.

If there is a high volume of messaging, many TCP sockets may end up in the TIMED_WAIT state. Eventually the system may run out of sockets and all new TCP communication will stop until more sockets become available. This effect can be mitigated by using the setting USYS$TCP_PARAMS = nl. This is the no linger option of the TCP connector and ensures that sockets close instantly without going to the TIMED_WAIT state. 

**Subtopics**

  * Registering Clients with the Uniface Router  
For a Uniface client application to receive messages from another Uniface application (client or server), it needs to be registered with the Uniface Router. You can register a client application from the command line, in the client assignment file, or in Proc.
  * Message API Utility  
The Message API Utility sends messages to a Uniface application from a non-Uniface application. It exposes the remote postmessage mechanism to non-Uniface applications, so any component, regardless of its implementation or location, can send a remote message to a Uniface component.

**Related Information**  

postmessage

[$instancename](instancename.md "Return the name of the current component instance.")

[$instancepath](instancepath.md "Return the path with which the current instance is registered.")

/dnp

/ust

[$USE_PMQ](USEPMQ.md "Specify that the Uniface Router is to create a postmessage queue for each postmessage target application and an apart thread to deliver the postmessages from the queue to the target application.")

____________________

1|  A UTIMER component running in a Uniface Server runs in a separate thread from the main userver process, so communication is via the Uniface Router. For more information, see UTIMER.  
---|---