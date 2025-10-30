[📋 Table of Contents](../toc.md)

---

#  Differences Between Client/Server and Web Applications

When developing Uniface web applications, you need to be aware that they differ from Uniface client/server applications. They are constructed using different user interface elements, they are deployed in a different environment, and they need to be programmed differently.

The following table lists _some_ of the differences between a client/server and a web application, which you need to address when developing applications for the web.

Table 1. Differences Between Client/Server and Web Applications Issue  |  Client/server |  Web |  Notes  
---|---|---|---  
User interface |  Forms |  Server Pages |  For more information, see Forms and Server Pages.  
Field appearance  |  Widgets |  Rich set of JavaScript-based widgets for DSPs Limited set of controls for USPs |  For more information, see Widget Equivalents, Widgets for Static Server Pages, and Widgets for Static Server Pages.  
State |  Stateful |  Stateless |  You need to determine how to handle state management in web applications. For more information, see State Management Mechanisms.  
Interactive triggers |  Supported |  Not supported in USPs, except Detail for Button control. OnChange extended trigger in DSPs, and some widgets have a Detail trigger. |  For more information, see Triggers in Static Server Pages..  
Trigger activation |  The trigger corresponding to the user interaction is activated |  A fixed sequence of triggers is activated for each HTML request |  For more information, see Execution Sequence of Triggers and Operations in Web Applications.  
Component activation |  activate in startup shell |  URL in browser |  For more information, see [Calling Operations on Static Server Pages](Calling_Operations_From_URL.md "You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.").  
Handles |  Supported |  Not supported |  New instances of server page components must be created using component instance names, not handles. For more information, see newinstance.  
Menus and panels |  Supported |  Not supported |  The DropDownList widget can be used to mimic menu behavior  
Message frame  |  Unavailable |  Unavailable |    
Proc |  Client/server-specific Proc |  Web-specific Proc |  For more information, see Proc for Static Server Pages.  
Interactive Proc (such as askmess) |  Supported |  Minimal support |  message can be used with some switches in a web environment, and webmessage can be used in dynamic server pages. Consider the use of fields, functions, and HTML pages to pass messages and warnings to web application users.  
Locking |  Optimistic and Cautious  |  Optimistic only |  For more information, see Locking in Web Applications.  
Feedback of validation failure |  Automatically directed to the user |  Must be programmed |  For more information, see Error Triggers in Web Applications.  
Syntax checking |  Done by Uniface |  Done in the browser using, for example, JavaScript  |  For more information, see Syntax Checking in Web Applications.  
Startup shell |  Startup shell and a login screen  |  Authentication |  For more information, see [Authentication for Uniface Web Applications](Authentication.md "When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.").  
Testing and deploying |  Testing and deployment environment |  Testing and deployment environment, plus a web server, a servlet engine, and the Uniface Web Application Server. |  For more information, see Configuring the Web Test Environment and [Deploying Uniface Web Applications](Deploying_UNIFACE_Web_applications.md "The Uniface default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine for testing and deploying Uniface web applications. For production deployment, you can configure another web server and servlet engine to run Uniface applications after installation.")..  
GOLD key combinations |  Supported |  Not supported |