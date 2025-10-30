[📋 Table of Contents](../toc.md)

---

# Configure the Connection from the Client to the Server 

  1. Ensure that the network is operating properly by pinging the host server. 

For example, on Windows select Run from the Microsoft Windows Start menu and enter ping HostID, where HostID is the identifier of the host server. For example:
         
         ping ABC012345

If the connection is working properly, you should receive a reply similar to the following:
         
         Reply from 172.11.33.130: bytes=32 time=4ms TTL=255

  2. In the [PATHS] section of the client assignment file, specify the network connection string and credentials required for each required Uniface Server. 

For more information, see Path-to-Connector Assignments.

For example:
         
         [PATHS]
         $TCP1 = TCP:ABC012345+13001|username|password|Sales

     * $TCP1 is a user-defined path name

     * TCP is the three-letter code for the TCP/IP network connector 

     * ABC012345 is the machine where the Uniface Router is running

     * 13001 is the port on which the Uniface Router is listening for client requests

     * username|password is the username and password of the target server

     * Sales is the name of the Uniface Server (UST) as it is known to the Uniface Router

![Note icon](../images/note_icon.gif)Note: For better security, you can encrypt the user name and password using pathscrambler.exe. 

**Related Information**  

TCP/IP and IPv6 Connector

Pathscrambler

[$DEFAULT_TCP_HOST](DEFAULT_TCPHOST.md "Specify the default host identifier for the local host.")