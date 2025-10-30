[📋 Table of Contents](../toc.md)

---

# UROUTMON

UROUTMON is an internal component that enables you to write your own 4GL Uniface Router monitor to access and modify the Uniface Router's parameters and settings. 

## Calling Protocol

The following steps represent a typical calling protocol:

  * Call CONNECT once to establish a connection with the Uniface Router. Call it again only after a call to DISCONNECT. 

Call DISCONNECT to end your connection to the Uniface Router.

  * Call any non-privileged operation any number of times, whether or not you are a privileged user.

  * Call ADMLOGON to become a privileged user.

  * Call any operation any number of times if you are a privileged user.

  * Use GET_SERVERS and GET_CLIENTS to get static lists of servers and clients. For each client and server, the static information does not change, but there can be new clients and new servers.

  * Use GET_SERVER_DYN and GET_CLIENT_DYN to obtain continually refreshed information about specific clients and servers.

These dynamic operations also indicate if the static information needs to be refreshed. 

  * Use GET_UROUTER to get static data about the Uniface Router.

Use GET_UROUTER_DYN to obtain continually refreshed information about the Uniface Router.

## Operations

For descriptions of the available operations, see the sub-topics.

![Note icon](../images/note_icon.gif)Note: The GET_ operations return information in the form of entities. Some of them return multiple occurrences, while others return a single occurrence. 

## Return Codes

If an operation is successful, $status is set to 0. Otherwise one of the following codes is returned.

Table 1. Uniface Router Monitor Operation Return Codes Return code |  Description  
---|---  
0  |  Although normally means success, in some operations that return occurrences, it should be interpreted as an error. In all operations that can return an optional number of occurrences, the entity pointer will point to one empty occurrence.  
-1  |  General error, could have operation-specific meaning  
-2  |  Internal error: no context parameter at 3GL level, network message length inconsistencies, mismatch in local and remote privilege status  
-3  |  Request error: the Uniface Router did not receive a valid request code  
-4  |  Uniface Router Monitor and Uniface Router have incompatible versions   
-16  |  Network error: problems with sending or receiving network requests   
-17  |  Host identifier not valid   
-18  |  Connection error: network connect to Uniface Router failed   
-20  |  Uniface Routers $MAX_CLIENTS or $MAX_MONS limit exceeded. For more information, see [$MAX_CLIENTS](MAXCLIENTS.md "Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.") and [$MAX_MONS](MAXMONS.md "Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.").  
-21  |  Not authorized for privileged operation. For ADMLOGON, user name and/or password not valid   
-52  |  Call protocol error: CONNECT called when already connected, or other operation called when not connected   
  
**Subtopics**

  * [ADMLOGOFF](ADMLOGOFF.md)  
Become a non-privileged user of the Uniface Router.
  * [ADMLOGON](ADMLOGON.md)  
Become a privileged administrative user of the Uniface Router.
  * [CONNECT](CONNECT.md)  
Connect to the Uniface Router.
  * [DISCONNECT](DISCONNECT.md)  
Close the connection to the Uniface Router.
  * [GET_CLIENTS](GET_CLIENTS.md)  
Get static information about clients registered with the Uniface Router.
  * [GET_CLIENT_DYN](GET_CLIENT_DYN.md)  
Get dynamic information about a client registered with the Uniface Router.
  * [GET_SERVERS](GET_SERVERS.md)  
Get static information about servers registered with the Uniface Router.
  * [GET_SERVER_DYN](GET_SERVER_DYN.md)  
Get dynamic information about a server registered with the Uniface Router.
  * [GET_UROUTER](GET_UROUTER.md)  
Get static information about the Uniface Router.
  * [GET_UROUTER_DYN](GET_UROUTER_DYN.md)  
Get dynamic information about the Uniface Router.
  * [START_SERVERS](START_SERVERS.md)  
Start a number of servers under normal control by the Uniface Router.
  * [STOP_SERVERS](STOP_SERVERS.md)  
Stop one or more Uniface Servers.
  * [UROUTER_ASNRELOAD](UROUTER_ASNRELOAD.md)  
Reload the Uniface Routers assignment file. 
  * [UROUTER_DOYOUHAVE](UROUTER_DOYOUHAVE.md)  
Check if the Uniface Router has at least one client or server running with the specified attributes.
  * [UROUTER_SET](UROUTER_SET.md)  
Change settings for the Uniface Router.
  * [UROUTER_SET_UST](UROUTER_SET_UST.md)  
Change or create UST settings for the Uniface Router.
  * [UROUTER_SHUT](UROUTER_SHUT.md)  
Shut down the Uniface Router.