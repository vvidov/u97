[📋 Table of Contents](../toc.md)

---

# State Management Mechanisms

The stateless nature of the HTTP protocol means that Uniface server pages are stateless and must explicitly implement state management using one or more of the available state management mechanisms. 

No matter which mechanism is used to maintain state, minimum context information such as a session ID must be passed between the browser and the server to identify the rest of the state information. By default, the minimum state information is passed as a cookie to a browser. 

The Set State and Get State triggers contain default code for setting and retrieving state information, but you can elaborate this code to suit your preferences, state mechanism, and security requirements. 

Table 1. State Management Mechanisms State Management Mechanism |  Description |  More Information  
---|---|---  
Cookies |  Small files attached with the HTTP response and request for keeping state information. Uniface provides an automatic cookie mechanism for you to maintain state.  Using cookies requires less processing and fewer resources than maintaining state in tables because it is also not necessary to start a database session to store or restore state information. However, some Web servers have limitations on the size of a cookie and some browsers may be configured to not accept cookies. |  Uniface Cookies  
Temporary files |  Temporary files for keeping simple state information. You can use the filedump and fileload Proc statement to store and retrieve state information. |  Temporary Files and Tables for State Management  
Database tables |  Database tables for maintaining complex or high-volume state information.  Uniface provides an automatic temporary-table mechanism for you to maintain state through its state management component USYSSTAT.  |  Uniface Table-Based State Management  
URL-based state management |  URL followed by a context information. For USPs, if browsers are configured to not allow cookies, you can specify the session ID as a URL query string, or dynamically choose to use either a cookie or a URL depending on the browser.  ![Note icon](../images/note_icon.gif)Note: URL-based state management is not supported for dynamic server pages. |  Uniface URL-Based State Management  
Hyperlinks |  Similar to URL-based state management, but used to pass context information and parameters between different server pages. This technique is generally used in static server pages to go from an index page to a detail page. In a non-Web application, context information can be passed from one component to another through operation parameters. This is inapplicable for static web applications because operations called through a URL cannot have parameters defined in the component signature.  In web applications, the user context information is placed into the query string part of the URL following the question mark (?) and can be interrogated using $webinfo. A list can also be passed in the query string by separating items in the list with ampersands (&).  |  [Calling Operations on Static Server Pages](Calling_Operations_From_URL.md "You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.")  
Hidden fields |  Fields contained within the HTML code that are not displayed in the browser. You can save the state information into the hidden fields before the component is destroyed, and get them from the hidden field when dealing with next request.  Hidden fields are suitable for a small amount of state information.  |  [Creating Hidden Fields](Creating_Hidden_Fields.md "A hidden field is a field that is contained within the HTML code that is not displayed in the browser.")  
Authentication |  A mechanism of identifying users for access control.  This mechanism can also be used to trace user information. Once a user has been authenticated for a particular set of resources, the user name and password are available for the duration of the session until the browser window is closed. Combined with the temporary table mechanism, this user information can be used to identify which state-information record belongs to which user. |  [Authentication for Uniface Web Applications](Authentication.md "When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.")  
  
**Subtopics**

  * Uniface Cookies  
Uniface provides a cookie mechanism for state management. It also provides predefined Proc code in the Get State and Set State triggers so that the state of component variables are maintained automatically
  * Temporary Files and Tables for State Management  
You can use temporary files or tables for state management. In this case, you need to consider how to identify the records that belong to a specific user and how to clean up orphan records if the user does not return to the site.
  * Uniface URL-Based State Management  
A session is a lasting connection between a Web user and Uniface Web Application Server. It starts when a user starts to access a Web application and ends when the browser is closed, the time is expired, or the user logs out. Uniface generates a session ID for each session. 
  * [Creating Hidden Fields](Creating_Hidden_Fields.md)  
A hidden field is a field that is contained within the HTML code that is not displayed in the browser. 
  * [Calling Operations on Static Server Pages](Calling_Operations_From_URL.md)  
You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.

**Related Information**  

State Triggers