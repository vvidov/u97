[📋 Table of Contents](../toc.md)

---

# Network Connector Strings

Network connector strings are used in Uniface to specify a network location. They can be used to identify a target application, or to describe the current application.

NetworkMnemonic: { HostId }{+PortNumber} |{UserName}|{Password}|SymbolicName

## Arguments

  * NetworkMnemonic three-letter connector code; default is TCP, but it is not always possible to omit this value

  * HostIdhost name or IP address where the Uniface Router is running. If omitted, the default is localhost ( the current machine). The format of HostID determines the TCP protocol version to be used. For more information, see Host Identification for TCP/IP.. 

  * PortNumberport number on which the Uniface Router is listening. If omitted, the default value is 13001. 

  * UserNameuser name under which the target application is running. Required when identifying a target application; otherwise optional.

  * Passwordpassword for the Username account. Required in the path to an entity, service, or file; otherwise optional.

  * SymbolicNameapplication identifier, either the current application or a target application 

## Description

Network connector strings can be used in path assignments, command line strings, and parameters to identify a target application, or to describe the current application. 

For a target application:

  * The network connector string could be a path to an entity, or a service, or a file. In this case, both UserName and Password need to be specified, because they are required to start a server. 

  * The Destination parameter of a postmessage needs specify the UserName and SymbolicName because these are used in combination to identify an existing application. 

When a describing the current application using the $DNP path setting or /dnp command line switch, neither the UserName nor Password need be supplied. Although the UserName is used in the Uniface Router, the application determines its own UserName and provides it to the Uniface Router when registering.

The assignment setting $DEFAULT_NET can be used to specify the default values for all the arguments in a network connector string, except the SymbolicName. If $DEFAULT_NET is not specified, the argument default (if there is one) is used.

**Related Information**  

[$DNP](DNP.md "Specify the Uniface Router default network path.")

[/dnp](dnp.md "Register a client application or Uniface Server under a symbolic name with a Uniface Router.")

[$DEFAULT_NET](DEFAULT_NET.md "Set the default network path for clients, Uniface servers, or Uniface Routers.")