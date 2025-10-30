[📋 Table of Contents](../toc.md)

---

# Uniface Application Architecture

Uniface applications are based on a client/server architecture in which the user interface runs on the client and all other functionality runs on a server. 

At its simplest, a Uniface application can run in standalone mode on a single machine that fills both client and server roles. 

Figure 1. Standalone Client/Server Application  
![Graphical content.](../images/unifaceAppStandalone.png)

  * The Uniface runtime engine executes the application components. It ensures that presentation components are displayed to the user and sends and receives data via a DBMS driver. 

  * Uniface connectors (also known as drivers) enable Uniface to display a user interface, communicate over a network, access databases, and integrate with other technologies. These connectors give Uniface great flexibility in running on different platforms and in different environments. They also make it possible to use Uniface as an application integrator.

The basic architecture can be varied in many ways because Uniface supports web, mobile, and desktop applications that can be deployed in a distributed environment, in which web servers, databases, and Uniface application servers may be located on different networked servers.

The degree to which Uniface applications can be partitioned is dependent on the application design. For example, it is possible distribute an application so that forms run on the client and services run on a central server. For a web application, server pages are executed by a web application server that can communicate with services running in a Uniface application server. 

For more information, see [Distributed Client/Server Applications](uArch_CSwithRemoteServices.md "In a desktop or client/server Uniface application, Form components run on the client to provide the user interface, and Service components run on remote servers to access databases and provide centralized processing.") and Uniface Web Applications.

**Related Information**  

[Deployment Models](deployment_procedure.md "Uniface applications can be deployed according to a variety of deployment models, suitable for local, distributed, or internet access.")