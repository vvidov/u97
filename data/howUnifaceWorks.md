[📋 Table of Contents](../toc.md)

---

# How a Uniface Application Works

When developing Uniface applications it is important that you understand how Uniface processing works when the applications is running so that you can influence application behavior appropriately. 

Uniface can run applications in several ways, and each approach uses specific types of components: 

  * Interactive desktop applications on Windows (GUI) or terminals (CHUI) use Form and Service components. For more information, see [How a Uniface Desktop Application Works](HowClientServerAppWorks.md "A desktop application consists of a startup shell and one or more form components, and can also have service and report components that are usually run on a remote server.").

  * Interactive web applications use Dynamic Server Page and Service components. For more information, see How a Uniface Web Application Works. 

  * Interactive mobile applications on Android or iOS use Dynamic Server Page (DSP) and Service components. 

  * Static web application use Static Server Page (USP) and Service components. 

  * Non-interactive (batch) process on various server platforms use Service and Report components.

The type of component also determines the available triggers, the way they are activated, and the way data is processed. 

## Uniface Runtime Engine

At the heart of a Uniface application is the Uniface Runtime Engine. It is responsible for instantiating components, interpreting user and system events, executing Proc, and communicating with the various types of connectors, such as a database connector and a network connector.

The runtime engine is built into the Uniface Server and Uniface executables. 

## Application Architecture 

Uniface applications conform to a client/server pattern, whether they are web applications. mobile apps, or enterprise desktop applications. Remote components such as services and reports run in a Uniface application server on a network host. The only truly local components are form components the make up the user interface of desktop applications. Dynamic and static server pages, which provide the user interface of web and mobile apps, are instantiated on the server and generate the HTML page that the user interacts with in the client browser. 

The simplest type of Uniface is a batch application, which requires no user interface. All components in a batch application are services running in a Uniface application server. 

Although it is possible to create a self-contained desktop application, Uniface is designed for enterprises which typically require access to large databases and distributed resources. The local Uniface runtime engine runs the form components and activates any other components that it needs, either locally or remotely. Communication is over TCP/IP.

For web and mobile applications, communication between client and server is handled by the HTTP protocol over the internet. For static server pages, the request-response cycle is relatively straight forward, with the complete web page being regenerated every time a new request is received. For dynamic server pages, the situation is more complexe because part of the DSP runs on the server side in a Uniface Web Application Server, and part of it can run and execute JavaScript in the client browser. 

**Subtopics**

  * Uniface Runtime Processing  
In a Uniface application, when an event occurs or a command is received, a process flow is started that can involve the startup shell used to start the application, the application components, and the entity occurrences and fields they contain. 
  * Trigger Activation  
Triggers can be activated by events originating from user actions (including structure editor functions), Proc statements, structure editor logic, and external events (such as asynchronous interrupts).
  * [Component Memory Management](componentMemoryManagement.md)  
At runtime, component instances require memory to handle the component definition and component data. This memory is not necessarily freed when the component instance is deleted. Memory used to initially execute a component can be reused by subsequent executions of the same component, depending on the component properties Drop Component from Memory and Keep Data in Memory. 
  * Occurrences  
An occurrence is the runtime instance of an entity. Although the entity determines the fields an occurrence may have, and some of its default properties and behavior, each occurrence is unique and contains one set of the fields, whether they contain data or not.
  * [Active Path](Active_path.md)  
The active path is the path to the data on which all your processing takes place, and where all the rules of that processing are applied. When the active path changes, the appropriate validation triggers are activated.