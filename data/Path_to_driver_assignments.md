[📋 Table of Contents](../toc.md)

---

# Path-to-Connector Assignments

Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers. 

  * A database connector path references a local database connector.

  * A network connector path references one or more networks, and is ordinarily terminated by a Uniface Server reference.

  * A Uniface Server connector path references a database server, file server, application server, component server, or ANY server. It must be preceded by one or more network references.

## Database Connector Path

A database connector path references a local database connector, which must be the only connector referenced in the path assignment.

Syntax:

$Path {=} DatabaseConnectionString

The syntax of the DatabaseConnectionString is:

DBmnemonic: { DBMS } | { UserName|Password }

  * $Pathname of a default path (for example $SOL) or an installation path (for example $INS_SOL), 

  * DBmnemonicthree-letter Uniface mnemonic for a database connector, for example SOL

  * DBMSdatabase name, when appropriate; for example, usys.db.

  * UserName DBMS logon name

  * Passwordpassword for UserName

For example:

     ;Path to local database
    $DBMS   SLE:D:\Uniface\Uniface Data\project\dbms\usys.db

![Note icon](../images/note_icon.gif)Note: The DBmnemonic, UserName, and Password may each be replaced by a question mark (?) or completely omitted. If the target connector requires the missing information, a Logon dialog box for the database is displayed. 

## Network Connector Path

A network connector path references one or more networks. Uniface only supports the TCP/IP network protocol.

![Note icon](../images/note_icon.gif)Note: A network connector path is ordinarily terminated by a UST, which references a Uniface Server.

Syntax:

$Path {=} NetworkConnectionString{+...NetworkConnectionString}{|UST} {/ex}

The syntax of NetworkConnectionString is:

TCP:{HostID}{+Port}|{UserName}|{Password} 

  * $Pathuser-defined path name.

  * TCPthree-letter Uniface mnemonic for the TCP/IP network connector. 

  * HostIDnetwork node name for the host, for example SERVERHOST or 127.0.0.1

The format of HostID determines the TCP protocol version to be used. For more information, see TCP/IP and IPv6 Connector..

  * Portport number on HostID on which the Uniface Router process is listening. 

  * UserNamelogon name and additional (operating system-specific) information to log on to HostID. Additional information might be, for example, a domain name used by HostID to validate UserName.

For example, Marketing\JohnDoe is used on Windows platforms, where Marketing is the domain name and JohnDoe is the user name, separated with a backslash (\). 

  * Passwordpassword of UserName to log on to HostID.

![Note icon](../images/note_icon.gif)Note: HostID (including Port), UserName, and Password may each be replaced by a question mark (?) or completely omitted. If the target connector requires the missing information, a Logon dialog box for the network is displayed.

  * USTUniface Server Type; name of a specific Uniface Server configuration that is declared in the [SERVERS] section of the Uniface Router assignment file urouter.asn on HostID. If the UST is omitted, the default UST is used (called DEFAULT).

  * /exUniface Server running on HostID is exclusive for this client session. The Uniface Server will not be shared with other client sessions. The /ex switch is allowed only after the last network connector reference in the list. For more information, see [/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.").

For example:

     ;Path to a server specified by the UST "gen"
    $TCP = TCP:host|user|password|gen

## Server Connector Path

A server connector path references a Uniface Server that is acting in a specific role. It is not needed if the Uniface Server can act in ANY role. 

A server connector path must always be preceded by one or more network references. It is therefore only found in the following path constructions:

$Path {=} NetworkPath + UnifaceServerRole:||

$Path {=} NetworkPath + DatabaseConnectorString

  * $Pathuser-defined path name

  * NetworkConnectorStringsee Network Connector Path. The network path usually terminates with the UST that identifies the Uniface Server. 

  * UnifaceServerRolethree-character code specifying the role that the Uniface Server is performing.

Table 1. Uniface Server Roles Code |  Server Role |  Description  
---|---|---  
ANY (or blank) |  ANY server  |  Performs all Uniface Server functions. User name and password are not required, but you can have multiple database paths or logins.  
Database connector code (such as SOL, DB2, ORA) |  Database Server |  Connects to the database connector.   
FIL |  File Server  |  Locates Uniface resources files   
SRU |  Application Server |  Executes the remote components of a Uniface application, such as services and reports.   
S3C |  Component Server |  Calls non-Uniface components that the Uniface application needs  
  
  * DatabaseConnectorStringsee Database Connector Path. There is only one database path or login. 

For example: 

     ;Path to database server on host
    $DATA = TCP:host|user|password|data + ORA:ORAUSYS:|dbuser|dbpassword

     ;Path to file server on host
    $FILESERVER = TCP:host|user|password|files + FIL:||

## Router Hopping

If more than one network connector is specified, Uniface hops via the Uniface Routers to the last one. The last Uniface Router needs logon information using UserName and Password; all other Uniface Routers accept any client. You can chain Uniface Routers up to the maximum of 8 Routers.

For example:

     ;Path to SOLID server on host2 behind a firewall
    $DATA = TCP:host1||| + TCP:host2|user|password|hop + ORA:ORAUSYS:|dbuser|dbpassword

![Note icon](../images/note_icon.gif)Note: You cannot use this path syntax for postmesssages or for DNP registration. You can register only to one Uniface Router and never via another Uniface Router. For more information, see [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.").

## DBMS Channels

For many field-level DBMSs, each path to a connector results in a _channel_ to that DBMS, in other words, a different logon. In most cases, Uniface supports as many open channels to the DBMS as the DBMS can handle. However, not all DBMSs support more than one logon. 

## Logon Information

When a path to a connector that requires logon information is accessed for the first time, the user must supply this information on a database or network logon dialog box, unless the required information is already available.

## Example: Typical Path Assignments on the Client

The following are examples of typical path assignments you might use in your client assignment files:

     ;Path to file server on host
    $FILESERVER = TCP:host|user|password|files + FIL:||

     ;Path to application server on host
    $APPLICATIONSERVER = TCP:host|user|password|services + SRU:||

     ;Path to component server on host
    $COMPONENTSERVER = TCP:host|user|password|components + S3C:||

     ;Path to ANY server on host
    $TCP = TCP:host+13001|user|?|ust + ANY:||

     ;Path to ANY server on host
    $TCP = TCP:host|user|password

     ;Path to exclusive database server on host
    $DATA = TCP:host|user|password|data /ex + SOL:SOLID:|dbuser|dbpassword

     ;Path to exclusive ANY server on host
    $TCP = TCP:host+13001|user|?|ust /ex

**Related Information**  

[/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")

[[XLOGIN]](_XLOGIN__84A7E753A4AAC9FB0FE82B5C77ED4C1F.html "The \[XLOGIN\] section specifies the network paths that require extended login.")

Uniface Server