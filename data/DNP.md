[📋 Table of Contents](../toc.md)

---

# /dnp

Register a client application or Uniface Server under a symbolic name with a Uniface Router.

/dnp=NetworkMnemonic: {HostID {+PortNumber} } { |||SymbolicName} 

## Parameters

  * NetworkMnemonic three-letter connector code; default is TCP but it is not always possible to omit this value

  * HostIdhost name or IP address where the Uniface Router is running. If omitted, the default is localhost ( the current machine). The format of HostID determines the TCP protocol version to be used. For more information, see Host Identification for TCP/IP.

  * PortNumberport number on which the Uniface Router is listening. If omitted, the default value is 13001. 

  * SymbolicNamea logical client ID for the Uniface client, or a UST for the Uniface Server. In combination with the user name, it uniquely identifies the application process. If omitted, use the /ust command line switch to supply the symbolic name. 

![Note icon](../images/note_icon.gif)Note:  The assignment file setting $DEFAULT_NET can be used to specify the default value for all the parameters except the SymbolicName. If $DEFAULT_NET is not specified, the parameter default (if there is one) is used.

## Description

For a Uniface client application, the only reason to register with the Uniface Router is to be able to receive postmessages. The combination of user name and symbolic name must be unique; otherwise, the registration will fail. 

For an automatically started Uniface Server, the Uniface Router appends this qualifier to the userver command line when it starts the server. The Uniface Server registers with the Uniface Router to let the router know that the startup was successful, that it is available to handle client requests, and that it can receive postmessages. 

Once an application or Uniface Server is registered under a client ID or UST, it cannot change its registration.

If a Uniface Server is started manually, /dnp and/or /ust must be supplied on the command line. For more information, see Starting Uniface Servers. 

It can also be used to register a started server with another remote Uniface Router.

**Related Information**  

[Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.")

Uniface Server Types (UST)

Starting Uniface Servers

Registering Clients with the Uniface Router

[$DNP](DNP.md "Specify the Uniface Router default network path.")

/ust