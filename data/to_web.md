[📋 Table of Contents](../toc.md)

---

# Bringing Client/Server Applications to the Web

Web applications are built on a completely different architecture from client/server applications, so converting a Uniface client/server application is not simply a matter of creating a new user interface. You need to address issues such as state management, data persistence, data retrieval, security and authentication, and much more. You will probably need to redesign and reprogram the application. 

For an overview of _some_ of the issues that you need to address when bringing client/server applications to the Web, see [Differences Between Client/Server and Web Applications](differencesBetweenCSAndWebApplications.md "When developing Uniface web applications, you need to be aware that they differ from Uniface client/server applications. They are constructed using different user interface elements, they are deployed in a different environment, and they need to be programmed differently.").

The amount of work required depends, in part, on the architecture of your current client/server application. Web applications are inherently multi-tier, with data access and most business logic handled on the server, and appearance and layout handled by the browser. If your current Uniface application already has this type of architecture, conversion will be easier. Otherwise, you will need to first componentize the application, or at least the part you intend to convert to the Web. 

Converting client/server applications to Web applications involves the following major activities:

  1. Modifying the Application Model. 

  2. Creating the User Interface.

  3. Implementing User Authentication.

  4. Calling Components in the Business Logic Tier.

**Subtopics**

  * Modifying the Application Model  
Modify the application model to ensure that data access, locking, syntax checking, and validation is compatible with the Web application.
  * Creating the User Interface  
The user interface of a Web application consists of server pages rather than forms. You can choose to use dynamic or static server pages, but in most cases dynamic server pages offer more flexiblity.
  * Implementing User Authentication  
A client/server application has a startup shell and often has a login screen to control user access. 
  * Calling Components in the Business Logic Tier  
In a form, you can create an instance of a service once and use it everywhere during the subsequent user interactions. This does not work in a server page, so it is better to directly activate the service.