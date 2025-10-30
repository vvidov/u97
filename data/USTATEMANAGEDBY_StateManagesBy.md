[📋 Table of Contents](../toc.md)

---

# State Managed By

Mechanism used to manage state for the component. 

Attribute | Value  
---|---  
Physical Property Name| USTATEMANAGEDBY  
Property Type| choice  
Value | Representation | Description  
---|---|---  
0| None| State management is not required. (default value) For server pages, do not use Unifaces state management.   
1| Cookie| Cookies are sent to the client browser. By reading the cookies, you can get the actual state information that was sent to the client browser by a previous request.  
2| State Management Component| Parameters are passed to a component operation that is responsible for maintaining state. For server pages, this is Unifaces state manager component.   
  
## State Managed by Cookie

If State Managed By is set to Cookie, it results in the pre-defined code in the Get State and the Set State triggers being compiled to:

Get State  
    variables  
    string WebServerContext, Cookie, Session, UserContext
    endvariables
       getitem/id Cookie, $webinfo("COOKIESIN"), "MY_VARLIST_COOKIE"
       getlistitems/id /component Cookie

Set State  
    variables  string WebServerCntxt, SessionId, Varlist
    endvariables  
       Varlist = $componentinfo($componentname, "VARIABLES")  
       putlistitems/id /component Varlist  
       putitem/id $webinfo("COOKIESOUT"), "MY_VARLIST_COOKIE", Varlist

## State Management Component

If State Managed By is set to State Management Component, it results in the pre-defined code in the Get State and the Set State triggers being compiled to:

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

**Related Information**  

[State Management Mechanisms](State_Management.md "The stateless nature of the HTTP protocol means that Uniface server pages are stateless and must explicitly implement state management using one or more of the available state management mechanisms.")

[Get State](Get_State.md "Location for handling component-specific preprocessing.")

[Set State](Set_State.md "Location for handling component-specific postprocessing.")

Define Server Page Properties