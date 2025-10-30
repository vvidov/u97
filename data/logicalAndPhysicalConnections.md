[📋 Table of Contents](../toc.md)

---

# Logical and Physical Connections

When a client application needs to connect to a Uniface Server, it does so via a Uniface Router, which makes the required physical connections from the client to the Uniface Server. The client may have multiple logical connections and each logical connection may pass over several physical connections.

For example, a client requires access to a shared server (server1) and an exclusive server (server2). The logical connections to these servers are specified in the client's assignment file:

     [PATHS]
    $SRV1 = TCP:abc012345+13001|user|password|server1 
    $SRV2 = TCP:abc012345+13002|user|password|server2 /ex

The Uniface Router (urouter) has been started with two listening ports:

     urouter /asn=urouter.asn tcp:+13001 tcp:+13002 

The Uniface Router's assignment file contains the following definitions for Uniface Servers server1 and server2:

     [SERVERS]
    server1 C:\uniface\common\bin\userver.exe /asn=userver.asn 
    server2 C:\uniface\common\bin\userver.exe /asn=userver.asn 

## Example: Connections to a Shared Server

When the Uniface client wants a connection to the shared server, the connection is established as follows:

  1. The client connects to the Uniface Router using the protocol, host, and port number specified by the $SRV1 path. 
         
         [PATHS]
          $SRV1 = TCP:abc012345+13001|user|password|server1 

  2. The Uniface Router starts the requested server (assuming it is not running yet), using the parameters specified by the UST definition for server1: 
         
         [SERVERS]
          server1 C:\uniface\common\bin\userver.exe /asn=userver.asn 

By default, the Uniface Router requests the Uniface Server to use the first port in the list of listening ports that uses the same network connector as the client. In this case that is TCP:+13001. So by default, the Uniface Router appends the /dnp qualifier to the servers command line: 
         
         /dnp=TCP:+13001

  3. The requested server registers its availability with the Uniface Router, and opens a network channel to the Uniface Router to do so. 

There are now two network connections: 

  1. Between the client and the Uniface Router.

  2. Between the Uniface Router and the Uniface Server. This connection is used for all further communication between the Uniface Router and the Uniface Server.

##  Connections to an Exclusive Server

When a client uses an exclusive server, the Uniface Server can inherit the connection that the Uniface Router has to the client, but this is only possible for the TCP/IP protocol. When using the /gates qualifier, it can create its own listening port and get the client to re-connect to that port. For example:

  1. When the Uniface client wants a connection to the exclusive server, it connects to the Uniface Router using the protocol, host, and port number specified by the $SRV2 path.
         
         [PATHS]
         $SRV2 = TCP:abc012345+13001|user|password|server2 /ex /gates=14000-14010

  2. The Uniface Router starts the requested server (assuming it is not running yet), using the parameters specified by the UST definition for server2: 
         
         [SERVERS]
         server2 C:\uniface\common\bin\userver.exe /asn=userver.asn

It adds a /dnp switch to the command line so that the Uniface Server can register its availability with the Uniface Router, in this case /dnp=tcp:+13002.

  3. Because the /gates switch was used in the UST definition, it finds an unused port in the given range that it can use to listen on. Assume that this is 14000.

  4. The exclusive Uniface Server registers with the Uniface Router using port tcp:+13002 and informs the Uniface Router that it is listening on port tcp:+14000. 

  5. The Uniface Router informs the client that it must reconnect to tcp:IP_Address+14000.

  6. The Uniface Router and client, close their connection with each other

  7. The client now connects directly to the exclusive Uniface Server, instead of via the Uniface Router. 

There are is now only one network connection, but several connections were made in the process of establishing this connection:

  1. Temporary connection between the Uniface client to the Uniface Router. It is closed after the Uniface Router informs that client to reconnect using port TCP:+14000.

  2. Temporary connection between the Uniface Server and Uniface Router when the Uniface Server registers with the Uniface Router. 

  3. Exclusive connection between the Uniface client and the Uniface Server.