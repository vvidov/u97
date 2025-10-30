[📋 Table of Contents](../toc.md)

---

# Uniface Router

The Uniface Router is a multi-threaded process (urouter) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.

The Uniface Router sits between the Uniface client applications and the Uniface Servers that execute client requests, such as data and file access and remote component activation. It can start Uniface Servers, and Uniface Servers that have been started elsewhere can register with a particular Uniface Router. For more information, see [Uniface Server](UNIFACE_Application_Server.md "The Uniface Server is a server-based process that enables Uniface clients to access remote resources or execute remote components. It can act as a data server, a file server, or an application server, and also provides web application support.").

The Uniface Router performs the following activities:

  * Starting and stopping Uniface Serversupon client request, the Uniface Router starts a Uniface Server. It can only start Uniface Servers on the same host where the Uniface Router itself runs. When it is started, the Uniface Router can also automatically pre-start Uniface Servers. 

Uniface Servers can be started as shared servers, which handle requests from many clients, or exclusive servers, which have a single, direct connection to the client. For more information, see [Shared and Exclusive Servers](sharedAndExclusiveServers.md "A Uniface Server can be started as a shared server, which can process requests from multiple clients, or it can be started as an exclusive server, which has a direct connection with the client.").

  * Load balancingthe Uniface Router determines how many Uniface Servers can be started and directs individual client requests to a particular server. The Uniface Router is responsible for load balancing the overall application.

  * Message passingthe Uniface Router can pass asynchronous messages between various Uniface processes. For more information, see [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.").

![Note icon](../images/note_icon.gif)Note: The Uniface Router must be executed with elevated privileges because it normally starts Uniface Servers that run under various user accounts. 

## Architecture

The Uniface Router maintains a thread for each client, and a linked list of all its Uniface Servers, including the connection setup information and parameters. 

At startup, the Uniface Router initiates network listen threads on configurable port numbers for up to four different networks. You can specify different network protocols, or the same protocols with different port numbers, or a combination. The port numbers are used by both clients and servers to connect to the Uniface Router. For more information, see [Stop and Start the Uniface Router](StartStopUrouter.md "There may be occasions when you need to stop and restart the Uniface Router for system administrative purposes.").

Every client sends its requests to the Uniface Router process via the specified port, and the Uniface Router determines which Uniface Server is most appropriate to handle each request, based on various criteria. 

## Uniface Router and Server Configuration

Each Uniface Router handles client requests using its own group of Uniface Servers. It is possible to have more than one Uniface Router on a machine, each working independently with its own group of servers. It is also possible for one Uniface Router to relay requests to another Uniface Router, (known as Router hopping) but this can degrade performance.

A Uniface Router can use Uniface Servers on other machines. The Uniface Router can only start Uniface Servers on the same machine where it is running, so servers on other machines must be started by other means. However, such servers can then register with the Uniface Router so that it can use them.

For more information, see [Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.") and [Starting Uniface Servers](StartingUnifaceServers.md "A Uniface Server can be started by the Uniface Router or it can be started manually and registered with the Uniface Router.").

## Multiple Threads

The Uniface Router is a multi-threaded process. You can calculate the number of threads that each Uniface Router process consumes at a particular moment:

  * One main thread.

  * One additional thread for each port to which the Uniface Router listens. 

  * One additional thread for each client connection. Potentially, there could be one thread per path, but some threads might handle multiple paths coming from the same client.

  * One additional thread for each asynchronous activate, for the duration of the activate; when finished, the thread disappears. 

  * One additional thread for each Uniface Server that is being started; it disappears as soon as the Uniface Server is ready to receive requests

## Monitoring and Administering Uniface Routers

The Uniface Router has no user interface, therefore information about its performance is not shown. The Uniface Router Monitor is provided for this purpose. This utility displays information about the Uniface Router and enables you to fine-tune its performance.

The Uniface Router Monitor is a Windows application, but it can connect to Uniface Routers running on other platforms.

## Failure Recovery

If the Uniface Router fails for some reason, it is automatically restarted after 10 seconds. 

![Note icon](../images/note_icon.gif)Note: On iSeries, the Uniface Router is _not_ automatically restarted if it fails.

On Microsoft Windows, the Uniface Router runs as a service that is configured to automatically restart. If it stops again within 60 seconds, it is restarted after 30 seconds. If it crashes a second time in 60 seconds, it is not restarted. To change this behavior, you can edit the properties in the Recovery tab of the Windows Services tool.

On Unix, crash recovery is controlled by a script file urouter.sh which will always restart the Uniface Router. If the Uniface Router fails, the script copies the last three core dumps. For more information, see urouter.sh.

On OpenVMS, crash recovery is controlled by a script file urouter.com which will always restart the Uniface Router if it ended abnormally. 

**Subtopics**

  * [Stop and Start the Uniface Router](StartStopUrouter.md)  
There may be occasions when you need to stop and restart the Uniface Router for system administrative purposes. 
  * [Installing the Uniface Router as a Service](InstallingURouterAsService.md)  
On Microsoft Windows, Uniface automatically installs the Uniface Router as a service. You can install additional Uniface Routers as separate services.
  * [Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md)  
To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.

**Related Information**  

[Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.")

[Stop and Start the Uniface Router](StartStopUrouter.md "There may be occasions when you need to stop and restart the Uniface Router for system administrative purposes.")

Uniface Router Processing on OpenVMS

Uniface Router Monitor