[📋 Table of Contents](../toc.md)

---

# Uniface Router Monitor

The Uniface Router Monitor is a Uniface application that you can use to fine-tune the performance of the Uniface Router while it is running. With it, you can identify problem areas, such as the following: 

  * Clients waiting for Uniface Application Servers that are not responding 

  * Uniface Application Servers with long queues 

  * Uniface Application Servers with poor response times 

  * Uniface Router with poor response time. 

## Scenarios

As the application manager, you might notice that a number of Uniface client applications seem to be performing slowly. You know there is only one Uniface Router running on a remote server machine. On your PC, your start the Router Monitor and connect it to the Uniface Router, and see the following:

  * Several clients and only one server

You check the /max setting for the servers UST and see that it is limited to one. More clients than usual are using this application today. You increase the /max setting to allow more servers to be started. 

  * One or two clients and many servers 

The peak load period is over but the servers that were started earlier are still running. You see that /maxidle value has not been specified (the default value is unlimited). You set /maxidle to 60 seconds and see the unused servers being stopped. 

  * Several clients and servers 

You decide to start another Uniface Router on another server machine to ease the load. You set the $MAXCLIENTS setting for the original Uniface Router (using the Router Monitor) and start the new Uniface Router (outside the Router Monitor). Because the client assignment files have fallback paths specified to the second Uniface Router, clients that are refused access to the first Uniface Router are passed on to the second Uniface Router. 

## Features

Once you have connected the Router Monitor to a Uniface Router, you can use it to perform the following tasks: 

  * Monitor the performance of the following: 

    * The Uniface Router to which the Router Monitor is connected 

    * The Uniface Servers that are using the Uniface Router, in list form and in detail 

    * The clients that are using the Uniface Servers, in list form and in detail 

  * Dynamically change Uniface Router parameters (privileged user only). These parameters are the ones that the Uniface Router reads from the [SETTINGS] section and [SERVERS] section of its assignment file urouter.asn. The changes that you make are not written to the assignment file; they apply only to the currently monitored Uniface Router. 

    * Uniface Router settings 

You can change the maximum number of clients, of Uniface Servers, and of Router Monitors that are attached to a Uniface Router, and you can change the value of $IOPRINT. 

    * Uniface server types (USTs) 

You can add new USTs, and change existing USTs, to modify the maximum number of Uniface Servers, maximum idle time, maximum number of requests, working directory, and command line switches. 

  * Stop and start Uniface Servers (privileged user only) 

  * Stop the Uniface Router (privileged user only) 

  * Reload the Uniface Routers assignment file (privileged user only)

You can reload the assignment file if you have changed Uniface Router parameters dynamically and wish to revert to the original settings. You can also make changes to the assignment file while the Uniface Router is running, then reload the assignment file to make them active.

## Restrictions and warnings

  * NLS and double-byte characters not supported

Like the Uniface Router, the Router Monitor does not provide NLS support. Clients have to use the same $SYS_CHARSET as the Uniface Router. 

Double-byte characters cannot be used, even if the user name is supplied in the assignment file. This means that server names, user names, and passwords cannot contain double-byte characters, for example Japanese characters, because you cannot log on to them using the Uniface logon form.

  * Performance degradation using Router Monitor

The Router Monitor is seen as another client in the Uniface Router. Each client has its own thread, including the Router Monitor. As each Monitor scans the other threads, it has to temporarily block that thread. 

If you are running multiple Router Monitors unnecessarily, stop the unnecessary ones and limit the problem by specifying the $MAXMONS assignment setting in urouter.asn.

  * The Uniface Router can start exclusive servers and connect clients to them directly. As the clients are disconnected from the Uniface Router, they are removed from its administration and disappear from the view in the Router Monitor.

  * In the new Uniface Router, the idle, busy, wait, and response fields are returned in ticks of 10 microseconds. Previously, on Unix it was seconds, and on Windows it was milliseconds. This might cause overflow problems with older Router Monitors. 

Using the new Router Monitor with an older Uniface Router results in an incompatible version error.

  * Even if a security driver is defined in the client and/or Uniface Router, it is not used. Plain text user names and passwords are sent over the network during Router Monitor logon and during the Start servers operation. 

The security-conscious user should avoid using the Start servers operation altogether. For the logon operation, you might define the user name and password for a protected or captive account; if the user name and password were discovered, they would be of limited use at the operating system level, but could still be used to do privileged operations on the Uniface Router.

**Subtopics**

  * [Monitoring the Uniface Router](Monitoring_the_UNIFACE_Router.md)  
The activities that you can perform with the Uniface Router Monitor depend on whether or not you are a privileged user. You must have privileged user status to use the Uniface Router Monitor to stop and start servers, stop the Uniface Router, and perform other privileged operations.

**Related Information**  

urmon

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")

[Uniface Server](UNIFACE_Application_Server.md "The Uniface Server is a server-based process that enables Uniface clients to access remote resources or execute remote components. It can act as a data server, a file server, or an application server, and also provides web application support.")

[Acquire Privileged User Status for the Uniface Router Monitor](Acquire_privileged_user_status.md "If you have privileged user status, you can use the Uniface Router Monitor to stop and start Uniface Servers, change Uniface Router settings, change and add Uniface server type \(UST\) settings, stop the Uniface Router, and reload the Uniface Routers assignment file.")

[Monitoring the Uniface Router](Monitoring_the_UNIFACE_Router.md "The activities that you can perform with the Uniface Router Monitor depend on whether or not you are a privileged user. You must have privileged user status to use the Uniface Router Monitor to stop and start servers, stop the Uniface Router, and perform other privileged operations.")