[📋 Table of Contents](../toc.md)

---

# Cross-Site Scripting

Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code (such as JavaScript, Java, Flash, ActiveX, or VBScript) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users. 

## Defenses

To make cross-site scripting more difficult, you can:

  * Verify the web users IP address. You can retrieve the Web users IP address using $webinfo("WEBSERVERCONTEXT") to obtaing the REMOTE_ADDR property and store it as part of the session state. With each request, you can validate the IP address in the Pre Request trigger or, on each component, in the Get State trigger. 

However, this does not prevent attacks by someone who shares the same IP address. It can also be frustrating for mobile users whose IP address is liable to change during a browser session. This method is also vulnerable to identity spoofing. For more information, see Identity Spoofing.

  * Change the value of the session ID with each request in the Post Request trigger, and validate that in the Pre Request trigger against the persisted server side state. This reduces the window of opportunity for an attack, and makes it easy to identify whether an attack has taken place. 

However, this has a serious side effect for browser usability because using the back button will also trigger an invalid session ID. 

You can regenerate a session ID in Proc using the following code: 
        
        variables
          string newSessionId
        endvariables
        ; Generate 128 bit random number
        newSessionId=$replace($uuid(),1,"-","",4)

The stored state needs to be updated to contain this new session ID. For more information, see State Management Mechanisms. 

**Related Information**  

Session Management for Web Applications

Interpreter Injection

[Cross-Site Request Forgery](crossSiteRequestForgery.md "Cross-site request forgery \(also known as CSRF or XSRF\), is a type of the web site attack in which a malicious script or URL sends an HTTP request to an external site for which the user is currently authenticated.")