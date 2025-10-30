[📋 Table of Contents](../toc.md)

---

# Deploying Applications

Deploying a Uniface application entails packaging and distributing the application resources to the most appropriate locations in the infrastructure. 

Uniface supports two modes of application deployment 

  * Standardized deploymentall application resources are packaged into one or more Uniface Deployment Archive (UAR) files. These are copied to the required locations, and Uniface accesses them directly from the UARs. This is the default deployment mode and provides an easy and flexible way to install the application and update it. Uniface itself is deployed in this way. 

  * Classic deploymentapplication resources are packaged into a variety of files, depending on the type of application resourceDOL files for compiled global objects, URR files for descriptors, and component files on the file system. These are bundled into UAR files for distribution, but are extracted to the target locations using the Deployment Utility. Uniface reads the application resources from these locations.

Existing customers who wish to continue using the classic deployment approach, can still do so.

In both modes, Uniface must be configured so that it can find the application data and resources, and execute them appropriately.

Uniface applications are infrastructure-independent, so they can be deployed into environments that include different hardware, operating systems, networks, databases, middleware, and transaction manager. The Uniface runtime environment acts as middleware, mediating between all these parts of the deployment environment. 

Uniface provides tools for defining, generating, and deploying the required application files into the desired target environment, whether that is host-based, client/server, or web-based. 

**Subtopics**

  * Application Resources  
Uniface application resources are the runtime components and libraries, HTML files, images, and other files that make up an application. 
  * Standardized Deployment  
In the standardized approach to application deployment, applications are packaged and deployed as Uniface archive files (UARs), each containing the components, descriptors, menus and other objects that need to be distributed together. 
  * Classic Deployment  
The classic deployment approach stores runtime objects in a variety of formats and locations. It is less compact and more complicated to use than the standardized approach. 
  * Standardized vs. Classic Deployment  
Uniface provides two ways for deploying applications. By default, the standardized approach is used, but if required, the classic deployment approach is still available. 
  * Distribution and Deployment Tools  
Uniface provides centralized, high-level functionality for assembling Uniface and non-Uniface application objects into deployment archives for deployment in runtime environments.
  * Deployment Models  
Uniface applications can be deployed according to a variety of deployment models, suitable for local, distributed, or internet access.

**Related Information**  

Configuring Applications

Uniface Applications