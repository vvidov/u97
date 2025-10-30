[📋 Table of Contents](../toc.md)

---

# $DEFAULT_NET

Set the default network path for clients, Uniface servers, or Uniface Routers. 

$DEFAULT_NET = Protocol:HostID+PortNumber{|UserName|Password} 

## Arguments

  * Protocolnetwork protocol. Uniface supports TCP.

  * HostIDidentifier of the host machine on which the Uniface Router is running. If omitted, the default is localhost. The format of HostID determines the TCP protocol version to be used. For more information, see Host Identification for TCP/IP..

  * PortNumberport number port number on HostID on which the Uniface Router process is listening. If omitted, the default value is 13001. 

  * UserNamelogon name and additional (operating system-specific) information to log on to HostID. Additional information might be, for example, a domain name used by HostID to validate UserName. 

  * Passwordpassword of UserName to log on to HostID

![Note icon](../images/note_icon.gif)Note: UserName and Password are ignored when using $DEFAULT_NET in the urouter,asn file. The Uniface Router uses the setting to determine which port it should listen on.

## Defaults

Assignment file: |  assignment files of clients, Uniface servers, and Uniface Routers   
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

The $DEFAULT_NET assignment file setting can be used to specify the default network path of the local host. 

Uniface programs search for the port number in the following order: 

  1. Path assignment setting in the [PATHS] section

  2. $DEFAULT_NET assignment setting in the [SETTINGS] section 

  3. Default port (13001) 

## Example: $DEFAULT_NET

For example, for a client it is useful to specify the default host name, port number, user name, and password to remove redundancy from the assignment file, for example: 

     [SETTINGS]
    $DEFAULT_NET = TCP:myhost+13005|guest|?
    
    [PATHS]
    $FILES = TCP:||| + FIL:|||
    $SRU = TCP:||| + SRU:|||

**Related Information**  

$DEFAULT_TCP_HOST

$DNP

TCP Connector Options

/dnp

urouter.asn

TCP/IP and IPv6 Connector