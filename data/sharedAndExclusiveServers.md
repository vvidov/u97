[📋 Table of Contents](../toc.md)

---

# Shared and Exclusive Servers

A Uniface Server can be started as a shared server, which can process requests from multiple clients, or it can be started as an exclusive server, which has a direct connection with the client. 

The exclusive server's connection with the client may be inherited from the Uniface Router, or it may have its own listening port. For more information, see [Logical and Physical Connections](logicalAndPhysicalConnections.md "When a client application needs to connect to a Uniface Server, it does so via a Uniface Router, which makes the required physical connections from the client to the Uniface Server. The client may have multiple logical connections and each logical connection may pass over several physical connections.") and [Network Connection Endpoints](networkConnectionEndpoints.md "All physical connections are created using TCP/IP. To establish a network connection, both endpoints of the connection must use the same protocol \(TCP\), and the same TCP/IP version \(TCP4 or TCP6\).").

Uniface Servers are usually started by the Uniface Router as required, but they can also be started manually, or using the UROUTMON API. By default, a Uniface Server is started as a shared server, but it can be started as an exclusive server using the /ex switch. 

## Performance Considerations

Both shared and exclusive Uniface Servers have consequences for performance.

Normally the best performance is achieved using exclusive servers, where the client talks directly to the server, but this also uses many resources. Using shared servers means all requests to servers are passed through the Uniface Router. This is slower, but because fewer resources are used, overall performance may be better. Re-directing requests from servers to other servers introduces extra steps. Many configurations are possible, but that the more steps involved in getting a message from the client to the server and back again, the more performance deteriorates.

Shared servers work best when client requests are short and stateless. When handling database requests that require large numbers of records to be selected, the specific server is locked for that client for the duration of the selection. If a component instance is created on a server, any subsequent activation of an operation on that instance must be routed back to that same server. This activate request then has to wait until that server becomes available, which may be some time if a large database request is underway for another client. This can also be the case if another client has also created a component instance.

**Related Information**  

[/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")