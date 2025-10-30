[📋 Table of Contents](../toc.md)

---

# /vfy

Instruct the Uniface Router to have a blocked connection thread check whether the connection must be verified, after the specified interval. 

/vfy=VerifyConnectionTimeout

VerifyConnectionTimeout specifies the maximum length of time that a client connection thread blocks receive requests before it checks whether a connection is still required. 

## Description

Use the /vfy switch on the network path setting in the clients assignment file. It should only be used if error -23 (Duplicate UST) repeatedly occurs when trying to reestablish a connection with the Uniface Router. 

This is analogous to the assignment setting $NET_TIMEOUT vfy=VerifyConnectionTimeout. The /vfy switch cannot override the $NET_TIMEOUT vfy setting. For more information, see [Use of uec and vfy]($NET_TIMEOUT_23FBA88233CE96D8F2CDA2DC7E399BDA.html#reference_23FBA88233CE96D8F2CDA2DC7E399BDA__section_61FB1026C58043BEB171B7EC009ED26F).

When set, the Uniface Router forces an open connection thread to stop blocking receive requests and check whether the connection must be verified. Verification is required only if a registration has been requested for an existing UST. If a broken connection is found, the registration is cleaned up so that the next reconnect request can succeed. 

Setting this switch affects the Uniface Router performance, so you must find a balance between the Uniface Router performance and the response time of the client after a client-side network failure. In general, you can set the /uec setting to a longer interval than the /vfy switch.

**Related Information**  

[$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")

[/uec](uec.md "Instruct the Uniface Router to check whether a connected client is still active, after a specified timeout interval.")