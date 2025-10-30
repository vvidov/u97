[📋 Table of Contents](../toc.md)

---

# Wireless Connectivity

Uniface mobile applications use TCP to connect to a remote Uniface Router via a wireless network. The Uniface Router provides access to the Uniface Server for remote execution of services and reports and to remote databases. Loss of connection is handled gracefully to ensure easy reconnection, or disconnection without loss of data integrity.

## Supported Wireless Protocols

Uniface supports the following types of wireless connectivity: 

  * Wifi

  * GPRS 

  * UMTS 

  * Bluetooth 

Connectivity via Bluetooth or the cradle is provided via ActiveSync connections accessible via TCP.

## Reconnection and Timeout

Uniface wireless network support ensures data recovery if the connection to the network is lost, for example, if you walk out of range of a WiFi hotspot. In this case, walking back into range re-establishes connectivity so that the Uniface servers that you had contact with are still there as if the connectivity was never lost. A configurable timeout setting ensures that Uniface does not permanently attempt to regain connectivity if the connection is really broken. 

When a connection to a remote Uniface server is lost, the Uniface Server keeps the client's state information for the duration of the timeout period. During this period, the Uniface client attempts to reconnect to the server. If the reconnect succeeds, the client can continue with the same status it had before. 

If reconnection fails within the timeout period, the Uniface Server relinquished the client's state, rolls back any transaction that was pending, and if it was an exclusive Uniface Server, ends the process. On the client, the active Proc statement that was waiting for the reconnection receives a negative $status. 

You can specify the length of the timeout period by setting the [$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.") assignment file setting.