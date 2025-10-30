[📋 Table of Contents](../toc.md)

---

# Implementing User Authentication

A client/server application has a startup shell and often has a login screen to control user access. 

A client/server application often has a startup shell and a login screen to control user access. A Web application does not need a startup shell. However, to convert the access control to the Web, a startup shell is needed for the Uniface server. For more information, see [Authentication for Uniface Web Applications](Authentication.md "When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.").

If the login screen is a Uniface form and you use the Uniface authentication mechanism, you do not need to convert it to a Uniface server page. However, the Proc code in the login form can still be reused for checking user name and password. 

One solution is convert the login form to a service. Activate this service to check the user name and password in the Pre Request trigger of the Uniface servers startup shell.