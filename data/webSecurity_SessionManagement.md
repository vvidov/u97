[📋 Table of Contents](../toc.md)

---

#  Session Management for Web Applications

Session management is intended to provide a robust and cryptographically secure association between authenticated users and their sessions. Using session management combined with secure HTTP (HTTPS), you can enforce authorization checks and prevent common attacks such as replay attacks, request forging, and man-in-the-middle attacks. 

A web server is free to forget about pages it has served in the past, so there is no explicit state. To tie state explicitly held on the server to a session in progress, an explicit session ID is stored somewhere in client-submitted data.

A session is a lasting connection between a web user (the browser) and the Uniface Web Application Server. It starts when the user starts to access a web application and ends when the browser is closed, when the session expiry time is exceeded, or when the user logs out (assuming a logout mechanism is provided). Uniface generates a unique session identifier (session ID) for each session, which can be accessed using the SESSION property of $webinfo("WEBSERVERCONTEXT").

![Note icon](../images/note_icon.gif)Note: The session ID is unique to the browser, so it is reused by the next user on the same browser. 

To safely identify a user in a session, you can: 

  * Remove the session ID when a user logs out of an application. If no logout functionality is provided, ensure you remove the session ID when a new user authenticates.

  * Bind the session identifier (session ID) and the user identifier (user name or user ID). This bundled information should be stored in an encoded session cookie. 

  * Have the application maintain the list of logged on user sessions in a table where the session ID and the user ID form the user session. When retrieving data from the table: 

    * Do not use a search profile on session ID: NULL. Doing so will retrieve all the occurrences on the table. 

    * Check that the retrieved occurrences are equal to one, so you are sure to only get the specified user session. 

For more information, see [State Management Mechanisms](State_Management.md "The stateless nature of the HTTP protocol means that Uniface server pages are stateless and must explicitly implement state management using one or more of the available state management mechanisms.").

## Threats

The session ID is unique and is therefore vulnerable to attacks in which the session ID is stolen and then used to mimic a user and gain further access to the application. The following topics describe some of the techniques used to steal session IDs, and how they can be prevented: 

  * [Session Fixation](sessionFixation.md "Session fixation is a web security threat in which a users session ID is set to one known to an attacker.")

  * [Session Sidejacking](sessionSidejacking.md "Session sidejacking is a type of security threat in which an attacker hijacks a session by intercepting and reading network traffic between two parties to steal the session cookie.")

  * Session replayusing a session ID, an attacker can replay a web session to masquerade as a user and gain access to a web application

  * [Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.")

  * [Eavesdropping](eavesdropping.md "Eavesdropping is a web security threat in which intermediate servers or sniffer programs intercept and read HTTP data packets as they traverse intermediate servers en route to their destination.") and [Cookies Containing Sensitive Data](sensitiveCookies.md "Cookies are vulnerable to man-in-the middle attacks if their secure attribute does not match the session connection \(HTTP or HTTPS\).")

## Guidelines

In general the following principles apply: 

  * Store authorization and role data only on the server side. 

  * Do not put hidden fields in data that is submitted to the server. If a field is hidden, it probably needs to be protected and only available on the server side. However, you could use a hidden field for sequence protection. 

  * Do not store session data in shared areas of the web servers disk. This is especially important if you use the filedump and fileload Proc commands to access temporary files containing session data. 

  * Ensure that the session ID is unique and tied to a specific HTTP client instance to prevent hijacking and replay attacks. For instance, you could use the combination of session ID and client IP address, which can be obtained using the $webinfo Proc statement. This information needs to be maintained on the server and validated in each request in the pre-request trigger. 

  * If the client is connected via a proxy server, the X_FORWARDED_FOR header contains the IP address of the proxy server, which should be used in addition to the IP address, if set. Like the IP address, this header can be obtained using the $webinfo Proc statement.

  * Ensure that session tokens expire on the Uniface side by explicitly removing them from after a timeout. The timeout should be 5 minutes for high-risk applications and no more than 20 minutes for low-risk applications. For highly-protected applications, do not use any mechanisms that prevent a session from idling out, and do not remember the user. Validating the session in the Pre-Request trigger is vital to ensure detection. 

  * Regenerate session IDs prior to significant actions, after a certain number of requests, or after a certain amount of time has lapsed. By expiring and regenerating tokens, you reduce the risk of session hijacking and brute force attacks. 

  * Detect situations in which a session token is captured, for example by spyware, viruses, or trojans. If a session token is captured, either on the network or on the client, then the account is prone to a replay or hijacking attack. To detect such situations, you could associate the session ID, IP address, and other attributes from the users headers in a hash. Should the hash change, then one of the details has changed and it is likely that a session fixation attack has occurred. This information needs to be stored on the server side and validated at each request in the Pre-Request trigger. 

  * Ensure that session tokens are invalidated and removed to prevent them from being used by the next user on a shared computer (for example, a kiosk or internet caf). This can be done by providing explicit login and logout functionality, which should invalidate the session on the web server, remove all state, and overwrite session cookies. 

Do not use the URL to transmit session IDs since these are often cached and cannot easily be removed from the browser's history. 

For an example of how you can generate, validate, and regenerate tokens associated with session IDs, see [Cross-Site Request Forgery](crossSiteRequestForgery.md "Cross-site request forgery \(also known as CSRF or XSRF\), is a type of the web site attack in which a malicious script or URL sends an HTTP request to an external site for which the user is currently authenticated.").

**Related Information**  

[Pre Request](Pre_Request.md "Trigger for handling generic processing that must be performed before activating a component operation in a web environment.")

[Session Management](SessionManagement.md "In a Uniface web application, an HTTP session is a lasting connection between a web user \(the browser\) and the Uniface Web Application Server \(WASV\). Uniface automatically generates a unique ID for each session, which it uses to bind state information held on the server with the current session.")

[State Management Mechanisms](State_Management.md "The stateless nature of the HTTP protocol means that Uniface server pages are stateless and must explicitly implement state management using one or more of the available state management mechanisms.")

[Using Uniface Default Cookies for State Management](Use_Default_Cookie_Mechanism.md "Uniface's default cookie mechanism makes use of the default Proc code supplied in the Get State and Set State triggers.")