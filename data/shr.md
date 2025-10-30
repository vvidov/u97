[📋 Table of Contents](../toc.md)

---

# /shr

Specify that the Uniface Router manages the connection between the client and the Uniface Server.

/shr

## Description

Use the /shr switch for a particular UST in the assignment file to specify that the Uniface Router should take the lead in managing the connection between the client and the Uniface Server. This is the default behavior for the Uniface Router.

/shr has the opposite effect of the /ex switch. Use the /shr switch for a particular UST in the Uniface Routers assignment file to override an exclusive connection request (/ex) from the client side. 

Although the /shr switch can be used in the clients assignment file, it has no effect. 

Table 1. Effect of /ex and /shr in Client and Uniface Router Assignment Files. 

The /ex switch for a particular UST on the client side works only if there is no corresponding /shr switch for that UST in the Uniface Routers assignment file. If the switch specified in the client's assignment file is different from the switch specified in the Uniface Router assignment file, the client's switch is ignored and a warning message is generated.

| urouter.asn  
---|---  
no switch  | /ex | /shr  
Client.asn | no switch | shared (default) | exclusive | shared  
/ex | exclusive | exclusive | shared + Warning message  
/shr | shared | Error message | shared  

**Related Information**  

[/ex](ex.md "Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.")

[Define Uniface Server Types (USTs)](Define_the_UST_for_a_UNIFACE_Application_Server.md "Each UST identifies a specific Uniface Server configuration. It can be defined in the assignment file of the Uniface Router, or it can be provided to the Uniface Router by a Uniface Server that has been started manually.")

[Registering Clients with the Uniface Router](Register_a_client_with_the_UNIFACE_Router.md "For a Uniface client application to receive messages from another Uniface application \(client or server\), it needs to be registered with the Uniface Router. You can register a client application from the command line, in the client assignment file, or in Proc.")

urouter.asn