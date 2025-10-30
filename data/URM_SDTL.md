[📋 Table of Contents](../toc.md)

---

# Server state

Dynamically display the details of the server selected on the Servers list form (Clients or Servers list form). The form heading shows the server ID of the selected server. 

## Fields

  * Current state 

A server can be in one of two states, which are displayed in the leftmost part of the field: 

    * Idlethe server is not handling a client request 

    * Busythe server is handling a client request 

The center part of the field displays Locked or Has context, when pertinent.

The rightmost part of the field displays Starting or Exiting, when pertinent.

  * Duration of last state 

The length of time the server has been in its last state 

![Note icon](../images/note_icon.gif)Note:  The units of time shown are ticks, 1/100 of a millisecond, or 10 microseconds. The time measures enable performance comparisons on the same machine but not across machines. 

  * Percentage of total time 

The percentage of the total lifetime of the server that was spent in each state

  * Requests handled 

The number of client requests handled 

  * Queues 

A server can have client requests queued for it. Two types of queues exist: 

    * Server 

A request in the server queue can be handled only by the current server since it is dependant on some internal state. This means that a newinstance Proc statement has already been performed. 

    * UST 

A request in the UST queue can be handled by any server with the given UST. 

  * Client 

The details of the client that issued the current or last request handled by the server: 

    * Host 

The host name and IP address on which the client is running 

    * PID 

The process ID of the client 

  * Transaction No 

If locked, the Uniface transaction number under which the client request is being handled. See the transaction=true property of the InstProperties argument of the newinstance Proc statement. 

**Related Information**  

[newinstance](newinstance.md "Creates a new instance of a component.")

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")