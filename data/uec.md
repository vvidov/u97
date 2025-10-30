[📋 Table of Contents](../toc.md)

---

# /uec

Instruct the Uniface Router to check whether a connected client is still active, after a specified timeout interval.

/uec=UnifaceExistCheckTimeout

UnifaceExistCheckTimeout specifies the maximum length of time that no communication is received from a client before the Uniface Router checks whether the client is still active.

## Description

Use the /uec switch on the network path setting in the clients assignment file. It should only be used if error -23 (Duplicate UST) repeatedly occurs when trying to reestablish a connection with the Uniface Router. 

This is analogous to the assignment setting $NET_TIMEOUT uec=UnifaceExistCheckTimeout. The /uec switch cannot override the $NET_TIMEOUT uec setting. For more information, see [Use of uec and vfy]($NET_TIMEOUT_23FBA88233CE96D8F2CDA2DC7E399BDA.html#reference_23FBA88233CE96D8F2CDA2DC7E399BDA__section_61FB1026C58043BEB171B7EC009ED26F).

When set, the Uniface Router asks the client to confirm that the connection is still required. If the client is no longer active, the connection is closed. If it is still active, the check ensures that the connection remains open. This ensures that a broken connection is detected before the client attempts to re-register the UST.

This is useful if your firewall automatically closes TCP channels that have been inactive for a specified period. By setting the uec timeout to a value that is shorter than the firewall timeout, you can ensure that the connection is not closed. 

Setting this switch affects the Uniface Router performance. You must find a balance between the Uniface Router performance and the response time of the client after a client-side network failure. In general, you can set the /uec setting to a longer interval than the /vfy switch.

**Related Information**  

[$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")

/vfy