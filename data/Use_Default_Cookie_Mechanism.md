[📋 Table of Contents](../toc.md)

---

# Using Uniface Default Cookies for State Management

Uniface's default cookie mechanism makes use of the default Proc code supplied in the Get State and Set State triggers.

  1. In the server page properties, set the State Managed by property as Cookie.

This results in the pre-defined code in the Get State and the Set State triggers being compiled to:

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

  2. In the server page, define the component variables.

  3. Use the component variables to keep the state information, the same as in non-Web applications.

The data assigned to the component variables are saved in the cookie with a key word MY_VARLIST_COOKIE when the Set State trigger is fired. When next request arrives, the Get State retrieves the data with the same key word as in the Set State and loads them into the component variables. Therefore, the values of the component variables are preserved between each request.

**Related Information**  

[Uniface Cookies](Uniface_Cookies_Mechanism.md "Uniface provides a cookie mechanism for state management. It also provides predefined Proc code in the Get State and Set State triggers so that the state of component variables are maintained automatically")