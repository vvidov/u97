[📋 Table of Contents](../toc.md)

---

# Stop servers

Stop a specific Uniface Server or stop several servers that match the criteria for Host, User, and/or UST, or that serve clients that match the criteria for Host, User, and/or UST. 

This form can be accessed only by privileged users.

## Fields

Table 1. Stop Server OptionsField | Description  
---|---  
Stop mode | Forcedservers are stopped immediately and clients are disconnected. The Uniface Server is stopped irrespective of its state. The stop message is sent to the Uniface Server, and subsequent client messages are not forwarded. Normalexisting clients are allowed to deliver requests to servers until the server reports it has no state, that is, it has no locks and no context (active component instances). At that moment, the server is stopped.   
Stop server with specific ID | ID of the server to stop. When a Uniface Server connects to the Uniface Router, it is assigned a unique ID number which you can see in the Servers list form.   
Stop servers matching profile | Stop servers serving clients matching profile. Enter some or all of the following matching criteria for servers or clients (the field contents are case-sensitive):

  * Hosthost name of the machine on which the servers or clients are running.
  * Useruser name under which the servers or clients are running.
  * USTUniface Server Type (UST) of the servers or clients.

The criteria you enter must be whole words; you cannot use Uniface-style profiles, such as `*` or `?`.  
Stop servers serving clients matching profile  

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")