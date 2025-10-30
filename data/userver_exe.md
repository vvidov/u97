[📋 Table of Contents](../toc.md)

---

# userver

Executable for the Uniface Server, located in the USYSBIN: (\bin) subdirectory. 

userver {/ust=...} {/dnp=...} {/drv=...} {/dir=...} 

## Switches

  * /ust

  * [/dnp](dnp.md "Register a client application or Uniface Server under a symbolic name with a Uniface Router.")

  * [/drv](drv.md "Specify the role of the Uniface Server.")

  * [/dir](dir.md "Specify the working directory for a Uniface application.")

## Description

Specify this executable and its command line switches when defining USTs in the urouter.asn file or when manually starting a Uniface Server.

If the Uniface Router listens to a port other than 13001, specify the port using the /dnp command line switch. Alternatively, define $DNP or $DEFAULT_NET in usys.asn or in the Server assignment file.

**Related Information**  

[Uniface Server](UNIFACE_Application_Server.md "The Uniface Server is a server-based process that enables Uniface clients to access remote resources or execute remote components. It can act as a data server, a file server, or an application server, and also provides web application support.")

userver.template