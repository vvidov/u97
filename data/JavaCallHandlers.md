[📋 Table of Contents](../toc.md)

---

# Java Call Handlers

Uniface supports several Java call handlers to handle calls to Uniface components. By default, it uses the Uniface VM, but you can use the Configuration Manager to specify that the Java VM or Uniface RMI Server should be used instead.

When you have to create instances for a component, UnifaceComponent queries the Configuration Manager for the type handler for this component. It then loads the required handler class. 

The handler values supported are as follows: 

  * uvm (default)Uniface VM; used by UnifaceComponent to handle embedded components.

  * jvmJava VM 

  * rmiRemote Method Invocation 

If you do not specify the handler, uvm is used as the default. Other handler types can have their own properties. 

## Properties used by the uvm handler

The uvm handler is used by UnifaceComponent to handle embedded components. The class uvmHandler uses the properties shown in the table: 

Table 1. uvmHandlers properties Property  |  Value   
---|---  
name  |  Uniface name of the component   
commandline  |  Command line to start an embedded Uniface VM   
asnname  |  Name of the .asn file   
apsname  |  Name of the .aps file   
workdir  |  Working directory for the embedded Uniface VM   
  
## Properties used by the jvm handler

There are no additional classes required for implementation of the activate method using Java classes because this is directly supported by UnifaceComponent. The parameters are passed, without modification, as Java objects. 

The class jvm handler has only one additional property, class, which is shown in the table: 

Table 2. jvmHandler properties Property  |  Value   
---|---  
class  |  The name of the Java class, not the file name, that implements the component   
  
## Properties used by the rmi handler

The class rmiHandler uses the properties shown in the table:

Table 3. rmiHandler Properties Property  |  Value   
---|---  
name |  The name of the service provided by an RMI server   
servername |  The host name of the RMI naming services. The default is an empty string, which indicates the local host   
serverport |  The port number the RMI name server listens to; the default is 2009