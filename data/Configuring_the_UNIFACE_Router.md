[📋 Table of Contents](../toc.md)

---

# Configuring the Uniface Router

To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.

## Before You Begin

To configure the Uniface Router on OpenVMS, you need:

  * SYSPRV, IMPERSONATE, and NETMBX privileges for Uniface Router. The SYSPRV privilege is needed when the user is not the owner. The IMPERSONATE privilege is needed whenever the Uniface Router must start a Uniface Server for a user other than the one running the Uniface Router. 

  * userver.template file. This file is required to start a Uniface Server; a default file is provided in [.common.bin], which can be edited to suit your requirements. 

The default assignment file is urouter.asn, located in the common\adm directory of the Uniface installation.

On iSeries, the assignment file is member UROUTER of physical file ASN in the installation library

  1. In the [SERVERS] section of the Uniface Router assignment file, define the Uniface Server Types (USTs) for the Uniface Servers to be accessed by the Uniface Router. 

Each UST identifies a specific Uniface Server configuration that can be used to start Uniface Servers. For more information, see Uniface Server Types (UST) and [[SERVERS]](SERVERS_3DEDED63CD603F933F4C909F6D787900.html "The \[SERVERS\] section specifies the server names \(USTs\) of Uniface Servers, and is used only in the Uniface Router assignment file \(urouter.asn\).").

For example:

Windows:
         
         [SERVERS]
         sales = "c:\Uniface\Uniface 9.6\common\bin\userver.exe" %\
                  /asn=\usr\sales\sales.asn /maxreq=100

  2. Optionally, in the [PRE_START] section, define Uniface Servers that the Uniface Router should automatically start when the URouter itself is started. 

In the urouter.asn file, add or edit the [PRE_START] section and define the servers to be started. For example:
         
         [PATHS]
         $SRV2 = TCP:+|user|P@55word|server2 /ex

For more information, see [[PRE_START]](PRE_START_796798AF60A2681A8626B4763AA5BFE9.html "The \[PRE_START\] section specifies Uniface Servers that the Uniface Router should automatically start. Each line specifies a server to be started and provides the same information that a client would provide when requesting a server.").

  3. Configure the default listener port and constraints.

The Uniface Router listens on up to four ports, which can be specified on the command line used to start the URouter. A port is specified by its network protocol, the Host ID and the port number. If no port is specified on the command line, or if a part of a definition is omitted, the URouter will use the $DEFAULT_NET assignment file setting to determine the missing value.

![Note icon](../images/note_icon.gif)Note: During Uniface installation, the value for the port is set in $DEFAULT_NET.

     1. If you want to change the Uniface Router port that was specified during installation, change the $DEFAULT_NET assignment setting. 

$DEFAULT_NET only allows you to specify one port number. For example, to change the port number to 14002:
            
            $DEFAULT_NET = +14002|||

![Note icon](../images/note_icon.gif)Note: Ensure that the port number is also changed in path assignments in any assignment files that map database paths across the network.

For more information, see [$DEFAULT_NET](DEFAULT_NET.md "Set the default network path for clients, Uniface servers, or Uniface Routers.").

     2. Optionally, in the [SETTINGS] section, specify the default settings to constrain the number of clients, Uniface Servers, and Uniface Router Monitors. 

        * [$MAX_SERVERS](MAXSERVERS.md "Specify the maximum number of shared Uniface Servers that the Uniface Router can start. This setting is not applicable to exclusive servers.")
        * [$MAX_CLIENTS](MAXCLIENTS.md "Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.")
        * [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.")
        * [$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")
  4. Configure the Uniface Router for asynchronous messages.

For each message arriving at the Uniface Router, it makes a new TCP connection and a new thread to handle that connection. If servers are slow or there is a high volume of messages, it can be useful to change some configuration settings. For more information, see [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.").

     1. To prevent the Uniface Router from running out of system resources, use the $USE_PMQ setting. 

This causes the Uniface Router to create a queue for each target application. Messages are deposited in the queue and the connection and handling thread are quickly released. Messages are then forwarded from the queue to the target application at the rate that it can read them.

     2. To ensure that TCP sockets close instantly without going to the TIMED_WAIT state, use the TCP connector option nl (no linger). 

USYS$TCP_PARAMS = nl

This can be useful when there is a high volume of messages. 

  5. On Windows, you can install multiple Uniface Routers and configure the way the Uniface Router recovers from unexpected failure. For more information, see Installing the Uniface Router as a Service.

  6. On Windows and Unix, you can change the way the Uniface Router recovers from unexpected failure. For more information, see [Configure Uniface Router Recovery](ConfigureURouterCrashBehavior.md "If the Uniface Router fails for some reason, it is automatically restarted.").

  7. Save your changes and restart the Uniface Router. For more information, see Stop and Start the Uniface Router.

**Subtopics**

  * Pre-Start Uniface Servers  
It is possible for the Uniface Router to automatically start Uniface Servers when the Uniface Router itself starts.
  * Stop and Start the Uniface Router  
There may be occasions when you need to stop and restart the Uniface Router for system administrative purposes. 
  * Installing the Uniface Router as a Service  
On Microsoft Windows, Uniface automatically installs the Uniface Router as a service. You can install additional Uniface Routers as separate services.
  * [Configure Uniface Router Recovery](ConfigureURouterCrashBehavior.md)  
If the Uniface Router fails for some reason, it is automatically restarted. 
  * [Configure Uniface Router Recovery on Unix](ConfigureURouterCrashBehavior_Unix.md)  
If the Uniface Router fails for some reason, it is automatically restarted. 
  * [Configure Uniface Router Recovery](ConfigureURouterCrashBehavior.md)  
If the Uniface Router fails for some reason, it is automatically restarted. 

**Related Information**  

Uniface Router

urouter.asn

[[SERVERS]](SERVERS_3DEDED63CD603F933F4C909F6D787900.html "The \[SERVERS\] section specifies the server names \(USTs\) of Uniface Servers, and is used only in the Uniface Router assignment file \(urouter.asn\).")

[[PRE_START]](PRE_START_796798AF60A2681A8626B4763AA5BFE9.html "The \[PRE_START\] section specifies Uniface Servers that the Uniface Router should automatically start. Each line specifies a server to be started and provides the same information that a client would provide when requesting a server.")

[$USE_PMQ](USEPMQ.md "Specify that the Uniface Router is to create a postmessage queue for each postmessage target application and an apart thread to deliver the postmessages from the queue to the target application.")

nl