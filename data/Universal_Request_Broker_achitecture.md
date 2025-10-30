[📋 Table of Contents](../toc.md)

---

# Universal Request Broker

The Uniface Universal Request Broker (URB) allows you to deploy an application independently of architecture. It provides the call-in and call-out mechanisms used to link various component implementations into an application. 

Uniface supports component-based deployment through the Universal Request Broker (URB) architecture. Under the URB architecture, components can have Uniface and non-Uniface implementations. Processing and storage of data in a component-based application is usually distributed and this is easily achieved with the URB architecture. 

The URB brokers requests transparently between different component types based on different interaction standards. The URB supports bidirectional, synchronous, and asynchronous communication between components. Components can access data in distributed databases and can be configured to run on any supported architecture.

The URB relies on a number of Uniface software engines, servers, services, and driver interfaces to ensure the successful operation of the deployment environment. Collectively, these servers, services, and driver interfaces are known as _service providers_. Although the URB supplies the _glue_ between loosely coupled components at runtime, it is not a single, separately installable product. 

**Subtopics**

  * URB Support for Middleware  
The Universal Request Broker (URB) architecture provides an open interface that connects Uniface and non-Uniface components in a distributed environment using middleware.
  * [Call-In](Call_in.md)  
Non-Uniface environments can call in to Uniface components. All communication is passed to the Uniface components, making it possible to create and delete instances of the Uniface components, invoke their operations, and pass data to and from the components 
  * [Call-Out](Call_out.md)  
Uniface components can activate non-Uniface components, a process known as _call-out_. 
  * Wrapping 3GL Components  
Uniface supports the reuse of old legacy code and packages to the 4GL developer by _wrapping_ the 3GL code so that the dependency and complexity are hidden. 3GL components can be executed through the application server. A wrapper component has an identifiable call-in and call-out interface that allows communication with Uniface via the Universal Request Broker. Developers no longer need to understand the 3GL addressed by the wrapper component. Uniface supports user-defined data types which reduces the time needed by developers to integrate existing code into the Uniface application.

**Related Information**  

URB Support for Middleware

[Uniface Application Middleware](unifaceMiddleware.md "Uniface middleware consists of various tools and processes that allow a distributed, heterogeneous collection of objects to work together over a network. The Uniface Router and Uniface Servers provide the basis for client applications \(whether desktop, mobile, or web\) to call in to the Uniface server architecture, and to call out to other technologies such as SOAP web services, RESTful web services, other URLs, or mail services.")

[Call-In](Call_in.md "Non-Uniface environments can call in to Uniface components. All communication is passed to the Uniface components, making it possible to create and delete instances of the Uniface components, invoke their operations, and pass data to and from the components")

[Call-Out](Call_out.md "Uniface components can activate non-Uniface components, a process known as call-out.")