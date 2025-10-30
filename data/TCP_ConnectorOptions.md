[📋 Table of Contents](../toc.md)

---

# TCP Connector Options

You can assign connector options by setting USYS$TCP_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

USYS$TCP_PARAMS = {ub=MaximumPacketSize} {, sb=MaximumSendBufferKB} {, rb=MaximumReceiveBufferKB} {, n=0|1} {, nl} {, prf=4|6} {, ka} 

## Options

  * [ka](ka.md "Enables the keep-alive mechanism, which checks that the TCP socket is still alive by periodically sending a packet to solicit a response from the peer. If a number of such packets are sent without receiving a response, the connection is closed.")

  * [n](n_nagling.md "Determines whether the Nagle algorithm is used to bundle data packets into larger network packets before they are sent.")

  * [nl](nl_tcp.md "No linger. Allows TCP sockets to be closed without delay and not enter TIMED_WAIT state.")

  * [prf](prf.md "Set the TCP/IP version preference to TCP4 \(IPv4\) or TCP6 \(IPv6\).")

  * [ql](ql.md "Determines the requested queue length, which controls how many concurrent client connection requests can be handled.")

  * [rb](rb.md "Set the maximum size of the TCP receive buffer, in kilobytes.")

  * [sb](sb.md "Set the maximum size of the TCP send buffer, in kilobytes.")

  * ub

## Description

You can use the TCP parameters to tune the TCP connector to improve performance. 

     [DRIVER_SETTINGS]
    USYS$TCP_PARAMS = ub=4096, sb=16, n=1, nl

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")