[📋 Table of Contents](../toc.md)

---

# /maxidle

Specify the maximum idle period for a shared Uniface Server. 

/maxidle=MaxIdleTime{TimeUnit} 

## Parameters

## Description

The /maxidle switch is used only in the [SERVERS] section of the Uniface Routers assignment file urouter.asn to specify the maximum time a shared server, identified by its server name (UST), is allowed to be idle (not handling any requests). 

If omitted, the default value for MaxIdleTime is -1, meaning an unlimited time period. If specified, MaxIdleTime must be a whole number. 

The optional TimeUnit is one of the following: 

  * sfor seconds (the default, if TimeUnit is omitted) 

  * mfor minutes

  * hfor hours 

  * dfor days 

  * wfor weeks 

You cannot combine time units, such as /maxidle=4w2d. 

The server will be stopped only if the following conditions, corresponding to the servers role, are true: 

  * No open files 

  * No open database transactions 

  * No open component instances 

For an example, see urouter.asn. 

**Related Information**  

[$NET_TIMEOUT](NET_TIMEOUT.md "Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.")

urouter.asn