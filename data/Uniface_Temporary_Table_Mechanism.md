[📋 Table of Contents](../toc.md)

---

# Uniface Table-Based State Management 

Uniface provides a built-in State Manager Component (USYSSTAT) that maintains state information in a table called USTATE. Code in the Get State and Set State triggers activates USYSSTAT operations to store data from component variables to the database table, and retrieve data from the table and load it into component variables. 

![Tip icon](../images/tip_icon.jpg)Tip: The component source is available as usysstat.xml in the \uniface\misc directory of the Uniface installation. The definitions of the USTATE table are contained in the umeta.xml file. You can use these sources a starting point or template for creating your own state management mechanism.

## Default Code in State Triggers

At runtime, default code in the Set State and Get State triggers of server pages activates operations on the USYSSTAT service if the server page property State managed by is set to State manager component:

Get State  
    variables  
       string WebServerContext, Session, UserContext
    endvariables
       WebServerContext = $webinfo("WEBSERVERCONTEXT")  
       getitem/id Session, WebServerContext, "SESSION"  
       UserContext = ""  
       activate "USYSSTAT".GetState(Session, $instancename, UserContext)  
       getlistitems/id /component UserContext

Set State  
    variables  
    string WebServerCntxt, SessionId, Varlist
    endvariables
       WebServerCntxt = $webinfo("WEBSERVERCONTEXT")  
       getitem/id SessionId, WebServerCntxt, "SESSION"  
       Varlist = $componentinfo($componentname, "VARIABLES")  
       putlistitems/id /component Varlist  
       activate "USYSSTAT".SetState(SessionId, $instancename, Varlist)

When the Set State trigger is fired, the data in component variables is stored in the USESSIONDATA field of the USTATE table. When next request arrives, the Get State trigger retrieves the state data and loads it into the component variables. Thus, the values of the component variables are preserved between each request.

## State Information

You control the state information you want to store by defining component variables and assigning values to them. For more information, see [State Information](StateAndSessionManagement_D91BF6740E024CA9A99764AB543DB52B.html#concept_D91BF6740E024CA9A99764AB543DB52B__section_E9543F92CBA148A98FE0E5CB8E533E43) and [Session Management](SessionManagement.md "In a Uniface web application, an HTTP session is a lasting connection between a web user \(the browser\) and the Uniface Web Application Server \(WASV\). Uniface automatically generates a unique ID for each session, which it uses to bind state information held on the server with the current session.").

USYSSTAT operations maintain and use the following state information in USTATE: 

  * USESSIONID (PK)session ID; it can be obtained by retrieving the value of SESSION in $webinfo("webservercontext").

  * UINSTANCENAME (PK)instance ID, you can get it using $instancename.

  * UTIMESTAMPDatetime value recording when the state record was created

  * USESSIONDATAGOLD-separated list of packed component variables 

**Related Information**  

USYSSTAT

[State Triggers](State_Triggers.md "Maintaining state information is an important aspect of developing Web applications. Uniface provides state triggers to get and set state information, and to provide pre- and post-processing.")