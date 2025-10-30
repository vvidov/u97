[📋 Table of Contents](../toc.md)

---

# Uniface Router Monitor

View static and dynamic information about the Uniface Router (URouter).

## Menus

Some menu items are available only to privileged users.

Table 1. Menus .  Menu  | Menu Item |  Description   
---|---|---  
File | Settings | Specify preferences or default settings to be used when you start the Uniface Router Monitor.  
URouter | Connect and Disconnect | Connect and disconnect tot the Uniface Router  
Authorize and UnAuthorize | Become a privileged user  
Show Dynamic or Hide Dynamic | View the current state or the Uniface Router  
Reload asn | Reload the Uniface Router's assignment file  
Change Settings | Edit Uniface Router settings; privileged users only  
Change UST | Edit server declarations of the Uniface Router; privileged users only   
Stop URouter | Stop the Uniface Router; privileged users only  
Servers | Show or Hide | Show or hide the list of servers  
Start or Stop | Start and stop servers; privileged users only  
Clients | Showor Hide | Show or hide the list of clients  
  
## Fields

Table 2. Static Information about the Current Uniface Router  Field  |  Description   
---|---  
Process Id | Process ID of the Uniface Router  
Start time | Date and time the Uniface Router was started  
Host name | Name and IP address of the host running the Uniface Router  
Connection network | Connection network to the Uniface Router, for example TCP  
Address / port | Connection address on the Uniface Router, for example, for TCP, the port number  
Listen network 1, 2, and 3 | Listen networks to the Uniface Router, for example TCP  
Address network 1, 2, and 3 | Listen addresses on the Uniface Router, for example, for TCP, the port number  
  
Dynamic information about the current Uniface Router is updated periodically (as specified by the Time between updates setting). These fields are displayed only if you choose URouter ► Show dynamic or this is set as a preference in the Settings.

Table 3. Dynamic Information about the Current Uniface Router  Field  |  Description   
---|---  
Privileged | Indicates whether you are authorized to change Uniface Router settings while it is running, to reload the Uniface Routers assignment file, to stop the Uniface Router, and to start and stop servers.   
State | Idle or Busy or Exiting  
Max clients | Maximum number of clients currently allowed. A value of -1 in this field, or in the next two Max fields, means unlimited   
Max servers | Maximum number of servers allowed;   
Max monitors | Maximum number of Uniface Router Monitors allowed  
Response time | Time taken for this Uniface Router Monitor to get this information from the Uniface Router (in units of 10 microseconds)  
Ioprint level | Current value of $IOPRINT for the Uniface Router  
Message | Message to new clients attempting to connect that are refused connection and to all other Uniface Router Monitors  
  
**Subtopics**

  * Monitor Settings  
Specify your preferences for the Uniface Router Monitor. 
  * [Connect / Get privileged](URM_LOGIN.md)  
Connect to a Uniface Router and/or become a privileged user.
  * URouter Settings  
Dynamically change settings for the Uniface Router currently being monitored. The changes to these settings take effect immediately.
  * URouter set UST  
Dynamically change a specific existing UST, or create a new UST, for the Uniface Router currently being monitored. 
  * [Clients or Servers](URM_LIST.md)  
Displays a list of clients or a list of servers connected to the Uniface Router. An opened-folder icon at the beginning of a line in the list means that there is an open Client state form or Server state form. Use the Monitor settings form (see Information about clients or Information about servers) to control which clients or servers are displayed 
  * [Client state](URM_CDTL.md)  
Dynamically display the details of the client selected on the Clients list form (Clients or Servers list form). The form heading shows the Host, IP address, and process ID of the client. 
  * Server state  
Dynamically display the details of the server selected on the Servers list form (Clients or Servers list form). The form heading shows the server ID of the selected server. 
  * Stop servers  
Stop a specific Uniface Server or stop several servers that match the criteria for Host, User, and/or UST, or that serve clients that match the criteria for Host, User, and/or UST. 
  * Start servers  
Start one or more Uniface Servers under Uniface Router control. 
  * Stop URouter  
Stop the Uniface Router in normal or forced mode. All new connection requests are refused and no new servers will be started. 

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")