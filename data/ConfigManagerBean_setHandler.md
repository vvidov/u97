[📋 Table of Contents](../toc.md)

---

# ConfigManagerBean.setHandler

Sets the component handler. 

void setHandler(String newHandler)

## Arguments

newHandlerhandler for the Java instructions; one of: 

  * uvmUniface VM (default)

  * jvmJava VM 

  * rmiRemote Method Invocation 

## Return Values

None. 

## Description

This method sets the component handler. If you do not specify the handler, uvm is used as the default. 

When you have to create instances for a component, UnifaceComponent queries the configuration manager for the handler type for this component. It then loads the required handler class. 

Table 1. Handler Properties Property  |  uvm  |  jvm  |  rmi  |  Value   
---|---|---|---|---  
name | X | X | X | uvm: Uniface name of the component  rmi: Name of the service provided by an RMI server   
commandline | X | X |  |  Command line to start an embedded Uniface VM  
asnname | X | X |  |  Name of the assignment file   
apsname | X | X |  |  Name of the startup shell file   
workdir | X | X |  |  Working directory for the embedded Uniface VM   
class |  | X |  | Name of the Java class, not the file name, that implements the component   
servername |  |  | X |  The host name of the RMI naming services. The default is an empty string, which indicates the local host   
serverport |  |  | X |  The port number the RMI name server listens to; the default is 2009   
  
## Handlers

The handler values supported are as follows: 

## Properties used by the uvm handler

The uvm handler is used by UnifaceComponent to handle embedded components. The class uvmHandler uses the properties shown in the table: 

Table 2. uvmHandlers properties Property  |  Value   
---|---  
name  |  Uniface name of the component   
commandline  |  Command line to start an embedded Uniface VM   
asnname  |  Name of the .asn file   
apsname  |  Name of the .aps file   
workdir  |  Working directory for the embedded Uniface VM   
  
## Properties used by the jvm handler

There are no additional classes required for implementation of the activate method using Java classes because this is directly supported by UnifaceComponent. The parameters are passed, without modification, as Java objects. 

The class jvm handler has only one additional property, class, which is shown in the table: 

Table 3. jvmHandler properties Property  |  Value   
---|---  
class  |  The name of the Java class, not the file name, that implements the component   
  
## Properties used by the rmi handler

The class rmiHandler uses the properties shown in the table:

Table 4. rmiHandler Properties Property  |  Value   
---|---  
name |  The name of the service provided by an RMI server   
servername |  The host name of the RMI naming services. The default is an empty string, which indicates the local host   
serverport |  The port number the RMI name server listens to; the default is 2009