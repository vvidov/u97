[📋 Table of Contents](../toc.md)

---

# Developing a Uniface Web Application

Developing a Web application is similar to developing any other Uniface application, but at each stage there are web-specific issues you need to address.

  1. Define an application model. For more information, see [Modeling the Application](Define_an_application_model.md "The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.").

Pay particular attention to the following:

     * Some triggers in an entity or a field are not available in Web applications, so code in these triggers has no effect. For more information, see Triggers in Dynamic Server Pages and Triggers in Static Server Pages.

     * Field syntax checking is handled differently in Web applications. For more information, see Syntax Checking in Web Applications.

     * When defining fields, set the default Widget Type for fields that appear in static or dynamic server pages. The widget types for the different server pages are not the same. For more information, see Widget Equivalents.

     * Locking and validation behave differently from client/server applications. For more information, see Locking in Web Applications and Validation in Web Applications.

  2. Define service components to handle the business logic, including state and transaction management in your Web application. For more information, see [Business Logic Components](businessLogicComponents.md "Business logic components typically handle data processing and manipulation tasks, providing services to other components. The Uniface logic components are the service, session service, and entity service"). 

  3. Define server pages for the user interface. Define the component structure in the Server Page Editor and create the layout in either the integrated Server Page Layout Editor or in the HTML editor of your choice. For more information, see [Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.") and [Constructing Static Server Pages](Constructing_Server_Pages.md).

  4. Program the server pages using Proc. For more information, see [Programming in Static Server Pages](Coding_in_Web_Application.md) and Proc for Dynamic Server Pages..

In addition to locking, validation, and syntax checking, state management and authentication also behave differently from non-Web applications. 

     * State Management Mechanisms

     * [Authentication for Uniface Web Applications](Authentication.md "When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.")

     * HTTP Headers .

  5. Compile, test, and debug the application. For more information, see [Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.")..

  6. Deploy and configure the application. For more information, see [Deploying Uniface Web Applications](Deploying_UNIFACE_Web_applications.md "The Uniface default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine for testing and deploying Uniface web applications. For production deployment, you can configure another web server and servlet engine to run Uniface applications after installation.").

**Related Information**  

Dynamic Server Pages

Static Server Pages