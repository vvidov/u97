[📋 Table of Contents](../toc.md)

---

# $DEFAULT_TCP_HOST

Specify the default host identifier for the local host. 

$DEFAULT_TCP_HOST = localhost | HostID

## Arguments

HostIDidentifier of the host machine on which the Router is running. If omitted, the default is localhost. The format of HostID determines the TCP protocol version to be used. For more information, see Host Identification for TCP/IP..

## Defaults

Assignment file: | assignment files of Uniface Servers and the Uniface Router   
---|---  
Section: | [SETTINGS]  
Default value: | localhost  
  
## Description

Use the $DEFAULT_TCP_HOST assignment file setting in the [SETTINGS] section of the assignment files of Uniface Servers and the Uniface Router to specify the default host identifier for the local host. 

To determine which protocol version should be used to create a listening port, the TCP connector attempts to discover the IP addresses for the local machine. Because the protocol version is derived from the format of the host identifier, either as a literal IP address or as a name that resolves to an IP address, the $DEFAULT_TCP_HOST setting provides some flexibility as to which protocol version is used for this listening port. 

This setting is especially useful in an exclusive server assignment file, because it unambiguously specifies the identifier for the local host. 

**Related Information**  

[$DEFAULT_NET](DEFAULT_NET.md "Set the default network path for clients, Uniface servers, or Uniface Routers.")

TCP Connector Options

TCP/IP and IPv6 Connector