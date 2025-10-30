[📋 Table of Contents](../toc.md)

---

# [PRE_START]

The [PRE_START] section specifies Uniface Servers that the Uniface Router should automatically start. Each line specifies a server to be started and provides the same information that a client would provide when requesting a server.

[PRE_START]  
NetworkConnector:{ HostId}{+{PortNumber}|{UserName}|{Password}(|UST} {/ex | /shr} {/su | /nosu}

For example: TCP:+13002|user|P@55word|server2 /ex

## Arguments

  * NetworkMnemonic three-letter connector code; default is TCP, but it is not always possible to omit this value

  * HostIdhost machine where the Uniface Router is running that handles requests for a Uniface Server. 

  * PortNumberport number on which the Uniface Router is listening. If omitted, the default value is 13001. 

![Note icon](../images/note_icon.gif)Note: HostId and PortNumber are not directly used in the [PRE_START] section. For information on how they can be used here, see Guidelines.

  * UserNamelogon name and additional operating system-specific information to log on to the Uniface Server. On Microsoft Windows, additional optional information may include a domain name to validate UserName, for example: Mydomain\Me.

  * Passwordpassword of UserName under which the Uniface Server runs. 

  * USTUniface Server Type; specifies a Uniface Server configuration that is declared in the [SERVERS] section.

## Switches

  * /exFor more information, see [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.").

  * /shrFor more information, see /shr.

  * /suFor more information, see /su.

  * /nonsu (Unix only) For more information, see [-nosu](nosu.md "Direct the Uniface Router to start the Uniface Server via the remote shell -rsh.").

  * /uecFor more information, see /uec.

  * /vfyFor more information, see /vfy.

The /ex switch can be specified in the [PRE_START] line after the UST, or in the UST definition in the [SERVERS] section. Other switches may be specified only in the UST definition in the [SERVERS] section

## Description

The [PRE_START] section is available only in the Uniface Router assignment file (urouter.asn). It enables the Uniface Router to automatically start Uniface Servers when the Uniface Router itself starts. This can be useful when: 

  * The server to be started is effectively a service that should always be available and that has no direct client connection.

  * You want to have a server already available for a client the moment the client connects to the server.

Pre-starting servers ensures that they are available directly after rebooting the machine.

![Note icon](../images/note_icon.gif)Note: Pre-starting a server is a one-time action. The Uniface Router does not restart them if they unexpectedly exit. Such servers can be re-started by using the Uniface Router Monitor or UROUTMON component.

![Note icon](../images/note_icon.gif)Note: It is recommended that you use the Pathscrambler utility to encrypt paths in the [PRE_START] section to protect user names and passwords. For more information, see [pathscrambler.exe](pathscrambler_exe.md "The pathscrambler.exe executable takes an assignment file, text string, or path definition as input, and returns an assignment file or string in which specific data is encrypted and/or encoded. The returned file or string is used to obfuscate sensitive information in Uniface assignment files, Java Servlet settings, an the Proc open command.").

## Guidelines

  * Only ANY servers are supported for pre-start. For more information, see [Uniface Server Roles](UNIFACE_Application_Server_C15FF0B5FA9FCB756400B9F4B54CE2D0.html#concept_C15FF0B5FA9FCB756400B9F4B54CE2D0__section_EEC6115F4A4D4D29B7AE791DFE7A59B5).

  * Each line must specify the UST of a single server as given in the [SERVERS] section, because each line causes the Uniface Router to pre-start a single server. 

  * The HostId is optional and may be left empty, because the Uniface Router determines this information from its own administration. However, the pipe symbol is required. For example: tcp:|user1|pass1|ust1. 

  * You can optionally use HostId or PortNumber to make lines unique in order to start more identical servers. They have no other function in this context. For example, to pre-start two identical servers on the same machine, while still adhering to the uniqueness rule, specify unique host names on two lines:
        
        [PRE_START]
        tcp:host1|user1|pass1|ust1
        tcp:host2|user1|pass1|ust1

  * Servers are started in the order they are specified in the [PRE_START] section, without exceeding the $MAXSERVERS or /max limit specified for the UST.

## Example: Using [PRE_START]

In the following example, the Uniface Router starts three servers, one for each of the three unique lines in the [PRE_START] section. Two of these are started using the [SERVERS] section ust1 definition for server1, and the third server using the UST definition for server2. 

     [PRE_START]
    tcp:host|user1|pass1|server1
    tcp:host|user2|pass2|server1
    tcp:host|user2|pass2|server2

    [SERVERS]
    server1 = userver /asn=asn1.asn /dir=d:\dir1
    server2 = userver /asn=asn2.asn /dir=d:\dir2

**Related Information**  

[[SERVERS]](SERVERS_3DEDED63CD603F933F4C909F6D787900.html "The \[SERVERS\] section specifies the server names \(USTs\) of Uniface Servers, and is used only in the Uniface Router assignment file \(urouter.asn\).")