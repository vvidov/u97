[📋 Table of Contents](../toc.md)

---

# Using Network Connectors

The TCP network connector is automatically available in all Uniface installations. To make use of it, you only need to specify it in the path assignments used to connect to the desired Uniface Server. These paths always go via the Uniface Router, which starts a Uniface Server when a client requests it. 

Paths are defined in assignment files:

  * The assignment file of the client specifies the paths to the Uniface Servers it needs to access.

  * The assignment file of the Uniface Router identifies the Uniface Servers it can start and the commands and parameters used to start them. 

  * The assignment file of the Uniface Server defines the paths and options for the data or services it provides.

For more information, see [Path-to-Connector Assignments](Path_to_driver_assignments.md "Path-to-connector assignments are used in client assignment files to provide logon information for local database connectors, network connectors, and Uniface Servers.") and [Network Connector Strings](networkConnnectorString.md "Network connector strings are used in Uniface to specify a network location. They can be used to identify a target application, or to describe the current application.").

## Configuring Network Paths and Connections

The Uniface Router always represents the server in a client/server connection, and it controls one or more Uniface Servers. To configure the connection from the Uniface Router to the Uniface Server, you need to configure the Uniface Router. For more information, see [Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.").

You can use the following assignment settings to set network defaults: 

  * $DEFAULT_TCP_HOSTset the default host identifier of the local host. For more information, see [$DEFAULT_TCP_HOST](DEFAULT_TCPHOST.md "Specify the default host identifier for the local host.").

  * $DEFAULT_NETset the default network path for the application. For more information, see [$DEFAULT_NET](DEFAULT_NET.md "Set the default network path for clients, Uniface servers, or Uniface Routers.").

  * $DNPspecify the default network path to the Uniface Router. For more information, see [$DNP](DNP.md "Specify the Uniface Router default network path.").

  * $NET_TIMEOUTset the maximum length of time that one or more specified network activities can continue. For more information, see [$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.").

  * $NET_FMTspecify the compression or conversion format used to return a hitlist from the server to the client. For more information, see [$NET_FMT](NET_FMT.md "Specify the compression or conversion format of hit data returned from the server to the client.").

You can use the USYS$TCP_PARAMS and USYS$TLS_PARAMS settings to configure the network connectors. For more information, see [TCP Connector Options](TCP_ConnectorOptions.md "You can assign connector options by setting USYS$TCP_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.").