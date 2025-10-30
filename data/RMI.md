[📋 Table of Contents](../toc.md)

---

# Remote Method Invocation

Uniface provides a simple generic RMI server application which serves Java components through the activate interface as part of its Java Call-In API. 

RMI allows you to treat remote objects and their methods as normal Java objects. Uniface provides a simple generic RMI server application which serves Java components through the activate interface. The RMI server can be used when a Java application wants to communicate with, for example, a remote Uniface VM. 

![Note icon](../images/note_icon.gif)Note: The RMI server does not work with Microsoft Java. 

## RMI Properties

The RMI server uses properties to find the names of the components it serves, and how these components are implemented. The RMI server uses the Configuration Manager with property prefix uniface.rmiserver.

Table 1. Properties Available to the RMI Server  Property  |  Value   
---|---  
port |  The port number to which this server listens. Default is 2009. If it is not 0, the server registers itself as a Java naming service. Otherwise, the server uses the existing Java naming services.   
componentnames |  A space-separated list of names of the services to be provided by this RMI server.   
componentname |  The name of a service to be provided by this RMI server. This name is added to the componentnames property.   
componentname0 |  See the componentname property.   
componentnamen |  See the componentname property. n starts with 1 and is incremented as long as the componentnamen property exists.   
  
When you specify a component name: 

  * Use componentname when there is only one component to be served. For example: 
        
        uniface.rmiserver.componentname=interestservice

  * Use componentnames when there is more than one component. For example: 
        
        uniface.rmiserver.componentnames=addorder delorder listorders

where addorder, delorder, and listorders are multiple components.

  * When there are many components, using componentnames becomes impractical, so componentnamen is preferable. For example: 
        
        uniface.rmiserver.componentname0=addorder
        uniface.rmiserver.componentname1=delorder
        uniface.rmiserver.componentname2=listorders
        uniface.rmiserver.componentname3=shiporders

The implementation of the components is controlled by normal properties. That is, with the prefix uniface.component.

The list of componentname properties is optional because the RMI Server can handle all newinstance requests dynamically. This means it can serve any component if no componentname properties are specified. If one or more componentname properties are specified, only those components can be handled by the RMI Server. If one of the componentname properties is specified as asterisk (*) (meaning all components), all components can be handled by the RMI Server. For example: 
        
        uniface.rmiserver.componentname=*

## Starting the RMI Server

The code for starting the RMI server takes the following format: 

    java properties com.compuware.uniface.RMIServer

where java is your Java invocation and properties are the required property settings. The following example shows the use of the Sun Java interpreter, java.exe, with property files:

    java  : Duniface.rmiserver.port=2009
     : Duniface.rmiserver.properties=rmisvc.props  
     : Duniface.component.properties=rmicpt.props com.compuware.uniface.RMIServer

**Related Information**  

[Java Call Handlers](JavaCallHandlers.md "Uniface supports several Java call handlers to handle calls to Uniface components. By default, it uses the Uniface VM, but you can use the Configuration Manager to specify that the Java VM or Uniface RMI Server should be used instead.")