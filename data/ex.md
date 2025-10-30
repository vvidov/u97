[📋 Table of Contents](../toc.md)

---

# /ex

Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.

/ex

## Description

Use the /ex switch in the clients assignment file to specify that the Uniface Router should create an exclusive connection from the client to the Uniface Server. By default, the Uniface Router starts shared servers. 

On Windows, Unix, ans OpenVMS, when /su is not used, the exclusive server inherits the connection to the client from the Uniface Router and uses the same port number as the Uniface Router. If this is undesirable, use the /gates switch with the /ex switch to enable a direct connection with the Uniface Server. For example, on a mobile device that periodically goes out of range of the server, you should use /ex with /gates to ensure that it can re-establish the connection when an exclusive connection is required. 

On iSeries, when /su is used, the exclusive server started by the Uniface Router creates a new listening port, then passes this port number back to the Uniface Router, which, in turn, passes the port number to the client.

The client then disconnects from the Uniface Router and reconnects to the started server directly on the port. The Uniface Router no longer routes requests from the client.

Use the /ex switch in either of the following places:

  * In the path declaration of the clients assignment file (Recommended)

  * In the path declaration for a UST in the [SERVERS] section of the Uniface Routers assignment file urouter.asn

![Note icon](../images/note_icon.gif)Note: Although you are allowed to use the /ex switch in the Uniface Routers assignment file, it is recommended that you use the /ex switch only in the clients assignment file.

Table 1. Effect of /ex and /shr in Client and Uniface Router Assignment Files. 

The /ex switch for a particular UST on the client side works only if there is no corresponding /shr switch for that UST in the Uniface Routers assignment file. If the switch specified in the client's assignment file is different from the switch specified in the Uniface Router assignment file, the client's switch is ignored and a warning message is generated.

| urouter.asn  
---|---  
no switch  | /ex | /shr  
Client.asn | no switch | shared (default) | exclusive | shared  
/ex | exclusive | exclusive | shared + Warning message  
/shr | shared | Error message | shared  
  
## Firewalls

Note that the use of the /ex switch has an effect on the use of a firewall. 

  * On Unix, with the inheritance mentioned above, only the port number used by the Uniface Router needs to be available through the firewall.

  * On other platforms, you should use the /gates switch to specify the range of ports that should be used for the exclusive connection, and hence to be made available through the firewall.

  * When a NAT (Network Address Translation) firewall is used between the client and the server, use the /hostrc switch with the UST declaration in the URouters assignment file to specify that the host name, rather than the IP address, should be used for reconnecting to the client.

## Failure Recovery

If an exclusive Uniface Server is killed or crashes, the recovery behavior depends on whether the /gates switch was used, because the use of /gates effectively turns off connection inheritance:

  * Without /gatesexecuting a subsequent operation returns and error; executing it again starts a new exclusive userver. 

  * With /gatesthe client attempts to reconnect until the timeout time has expired. Therefore, unless you are working in a WiFi environment or an environment with an unreliable network, it suggested that you set the assignment setting $NET_TIMEOUT cct= to a low value, such as 10. 

**Related Information**  

/gates

/hostrc

/shr

[$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")

Uniface Router

[Define Uniface Server Types (USTs)](Define_the_UST_for_a_UNIFACE_Application_Server.md "Each UST identifies a specific Uniface Server configuration. It can be defined in the assignment file of the Uniface Router, or it can be provided to the Uniface Router by a Uniface Server that has been started manually.")

Registering Clients with the Uniface Router