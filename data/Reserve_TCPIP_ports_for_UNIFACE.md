[📋 Table of Contents](../toc.md)

---

# Ensure TCP/IP Connectivity

  1. Ensure that there is a TCP/IP port available for use by the Uniface Router. 

In this documentation, 13001 is assumed to be the port used. To restrict the TCP/IP port for use only by Uniface, reserve TCP/IP ports for Uniface:

     1. Enter GO CMDTCP and select Add TCP/IP Port Restriction.

     2. Set the range of restricted ports and the *TCP protocol.

     3. Set the user profile that owns the UROUTER job as the user profile.

TCP/IP port assignment is optional and *IOSYSCFG authority is required to change the port assignment.

  2. Ensure that TCP services are running. 

Use the WRKTCPSTS command, specifying option 1, to verify that the TCP/IP interface is active. 

  3. Ensure that your TCP/IP domain is correctly configured. 

To check this, use the CL command CHGTCPDMN. The fields Host name and Domain name must be filled in correctly, otherwise the Uniface Router and/or Uniface Server may not work as expected.