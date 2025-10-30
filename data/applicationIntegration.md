[📋 Table of Contents](../toc.md)

---

# Integrating with Other Technologies

The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.

## Integrating with Third-Party Components

To integrate different technologies, Uniface supports:

  * Call-out to third-party componentsUniface applications can call operations or methods on third-party components, such as Web services, .NET, and C applications, via interface definitions (called signatures) that specify the component's operations and parameters. Uniface supports call-out to DBMS stored procedures, operating system commands, C, .NET (via COM), and SOAP. 

  * Call-in from third-party applicationsother applications can call in to Uniface via APIs and connectors. Uniface supports call-in from C, .NET (via COM), Java, and Web services. 

  * Embedding OCX and OLE controls into Uniface components

Most call-in and call-out is handled by the Universal Request Broker (URB), which is the Uniface interface. The URB relies on a number of Uniface software engines, servers, services, and driver interfaces to ensure the successful operation of the runtime environment. 

Uniface provides tools for importing, exporting, and defining component signatures, which define the interfaces of both Uniface and non-Uniface components. you can organize components into subsystems using the Component Integration Editor.

The documentation in this collection describes how to integrate Uniface with third-party products and technologies (except for platforms and databases, which are covered in other collections). It provides general information on Uniface call-in and call-out, before covering specific technologies.

## Integrating with Databases

Another type of integration is the ability to connect to different data sources. Via its database connectors, Uniface can maintain data in databases that support DML, including all leading relational databases and ODBC. For more information, see DBMS Support.

## Data Execution Protection

Third-party components that are integrated into Uniface applications must support the Data Execution Protection (DEP) policy. The DEP policy protects against attacks from web pages that insert executable code into data and then exploit some browser security hole to get that code to run. 

The DEP policy is automatically turned on when Uniface renders HTML (for example in the HTML widget), but it may also be turned on by your machine administrator to comply with a change in your company's security policy, or it may be turned on in the future by Uniface because of a change in Uniface's security policy.

It is highly recommended that you upgrade all third-party components to the latest versions available. 

**Subtopics**

  * Signatures  
A Uniface signature describes the remote interface of a component. The interface enables other components to address the component without knowing anything about the implementation. This allows components of different origin to communicate through their respective interfaces. 
  * Component Integration Editor  
The Component Integration Editor enables you to view and edit the component model. It provides an overview of the components in an application and the interactions between them. You do not need to know the internal details of the components, just their interfaces and the tasks they perform. 
  * Universal Request Broker  
The Uniface Universal Request Broker (URB) allows you to deploy an application independently of architecture. It provides the call-in and call-out mechanisms used to link various component implementations into an application. 
  * C, C++, and Other 3GLs  
Uniface provides an API that makes it possible to integrate Uniface applications and programs created in 3GL programming languages such as C, C++, Visual Basic, Cobol, Fortran, and Pascal.
  * COM and DCOM  
To connect with COM components, Uniface makes use of the Microsoft's DCOM architecture. Uniface includes a COM connector that provides an interface with DCOM, thereby enabling Uniface components to call and be called by COM components.
  * DDE Support  
Dynamic Data Exchange (DDE) a communication technology that enables applications running under Microsoft Windows to dynamically exchange data with another via a defined link between them. The communication between such applications is referred to as a _conversation_.
  * Java Call-In  
Uniface provides a Java interface that allows Java applications to call the operations of a Uniface component. The Uniface Java call-in functionality is currently available only on Microsoft Windows platforms. 
  * Operating System Commands  
Uniface enables you to pass commands to the operating system and catch the returned output using the COMMAND and COMMANDOUT operations.
  * Service Stored Procedures (SSPs)  
Uniface supports the execution of DBMS stored procedures by using the activate statement to address a Stored Procedure Component defined with the Signature Editor. This concept is referred to within Uniface as Service Stored Procedures.
  * SMTP and POP3 Email  
Uniface provides support for sending and receving email using the SMTP and POP protocols.
  * Transaction Processing Monitors  
Transaction Processing (TP) monitors constitute an extra layer between the client processes and various servers. They provide a comprehensive set of functions for scalability and dynamic load balancing, which are not available in standard client/server tools and DBMSs. 
  * Web Services  
A web service is software that makes its functionality available over the Internet. 
  * XML Facilities  
The Extended Markup Language (XML) provides a standardized format for exchanging information. Uniface uses XML to import and export Repository data as well-formed XML, and to communicate between components using XML streams. It also provides a variety of ways to read, write, parse, and manipulate XML so that you can convert and transform it into other formats and data structures.