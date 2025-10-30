[📋 Table of Contents](../toc.md)

---

# URB Support for Middleware

The Universal Request Broker (URB) architecture provides an open interface that connects Uniface and non-Uniface components in a distributed environment using middleware.

Middleware is software that sits between client and server to ensure that communication and balancing is optimal. The URB architecture provides all the necessary interfaces to the most popular middleware products available. The URB architecture supports the following classes of middleware: 

  * Transaction Processing (TP) monitorsTP monitors are used in large distributed applications that process transactions on the server and have a thin client handling the user interface. 

  * (Distributed) Object MiddlewareUniface supports COM/DCOM (Microsofts standard for Windows) which is an extension to the OLE standard (Object Linking and Embedding). Uniface offers support for Java and the ability to distribute the Java or Uniface components over the network using the Remote Method Invocation (RMI) Server. 

  * Custom-built interfacesCustom-built interfaces can be constructed to provide access to other third-party middleware.