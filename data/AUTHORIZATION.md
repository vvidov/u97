[📋 Table of Contents](../toc.md)

---

# AUTHORIZATION

Instructs the WRD that user authorization is required. 

## Description

Possible parameter values:

  * REMOTE_USER

Specifies that the Web server should perform the authentication (anonymous is not accepted). The Web server identifies the remote user and makes the user name known to the WRD to pass to the Uniface Application Server. For more information, see Using Web Server Authentication..

  * Realm

The name of the Realm in which the user is allowed to request Web pages. BASIC authentication is performed by the Web server. The first time a user makes a request, the servlet instructs the browser to ask for a user id and password, which are passed to the Uniface Application Server. This combination can be verified by the Server, after which the user can request pages in this realm. For more information, see Using Uniface Authentication..

Default if omitted: NoneThe Web server determines whether, and what kind of, user authorization is performed. 

**Related Information**  

[Authentication for Uniface Web Applications](Authentication.md "When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.")