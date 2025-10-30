[📋 Table of Contents](../toc.md)

---

# Client state

Dynamically display the details of the client selected on the Clients list form (Clients or Servers list form). The form heading shows the Host, IP address, and process ID of the client. 

## Fields

  * Current state 

A client can be in one of the following states: 

    * Idlethe client is connected but no request is currently being handled 

    * Busythe client is connected and a request is being handled by a server 

    * Waitthe client is connected and has issued a request that cannot be handled, that is, it is waiting for a server to become available. 

  * Busy/waiting for server 

The server, identified by the UST and server ID, for which the client is waiting or with which it is busy 

  * At position in queue 

The position of the client request in the server UST wait queue and in the server ID wait queue. The position indicates how many other client requests will be handled before the one displayed in this form. 

  * Duration of last state 

The length of time the client has been in its last state. 

![Note icon](../images/note_icon.gif)Note:  The units of time shown are ticks, 1/100 of a millisecond, or 10 microseconds. The time measures enable performance comparisons on the same machine but not across machines. 

  * Percentage of total time 

The percentage of the total lifetime of the client that was spent in each state. 

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")