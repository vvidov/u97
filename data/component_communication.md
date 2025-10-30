[📋 Table of Contents](../toc.md)

---

# Communicating with Other Components

Instances of Uniface components can communicate with each other synchronously or asynchronously, either locally (in the same process), or remotely (between different processes, which may be on different hosts). 

This topic provides a brief summary of some of the commands and techniques that can be used to facilitate communication between components.

## Synchronous Communication

Synchronous communication is two-waya request from one component is dealt with and returned by the answering component before the initiator of the request can continue processing. Synchronous communication ensures that actions are performed in the correct sequence and that data remains synchronized between client and server. 

Components can communicate synchronously by means of the activate Proc statement, which activates an operation on another component (first creating the new component instance, if required). Operation parameters convey the required information to and from the activated component. For more information, see [activate](activate.md "Starts an operation on a specified component.") and Handles.

## Asynchronous Communication

Asynchronous communication is one-waythe sending component does not wait for a response before continuing. This is useful for parallel processing, such as printing a report while continuing other processing. 

Components can communicate asynchronously my means of inter-component messaging. Uniface provides several failities for this, including the postmessage Proc statement. For more information, see [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.").

Components can also be created or activated as asynchronous components using the /async switch with newinstance and activate. This can be useful, for example, for services and reports that do not need to return information to the calling component. 

## Remote Communication

Component instances that are running in different applications or in different Uniface Server processes do so via the Uniface Router. It is responsible for starting Uniface Servers to execute remote components in response to client requests. The Uniface Router is also responsible for transporting messages between components and maintaining the message queue if the component instance does not yet exist. For more information, see Uniface Router and Uniface Server.

## Communication in Web Applications

Asynchronous communication is also used in web applications for communication between the client browser and the web server. This can lead to data conflicts resulting from competing parallel requests and responses. Uniface provides techniques and guidelines for avoiding such situations. For more information, see Race Conditions and Data Blocking.

In web applications, synchronous communication can be problematic because it occurs over the internet. This can slow communication and there is no guaranty that the server returns a response at all. Furthermore, there is no constant connection between data in the client and on the server to maintain data state, so special techniques are required to ensure that disconnected data is correctly synchronized For more information, see Disconnected Record Sets.

In web applications the activate JavaScript API can be used to asynchronously activate an operation on the current component instance. 

**Subtopics**

  * Disconnected Record Sets  
Disconnected record sets provide a way for components to maintain and share data and its state (such as whether the data has been modified) even when a connection to a database is not available. They are typically used for communication between web components (server pages and web services) and are usually implemented as XML, JSON, or Uniface Structs.

**Related Information**  

[activate](activate.md "Starts an operation on a specified component.")

newinstance

activate()

XML Facilities