[📋 Table of Contents](../toc.md)

---

# Web Application Vulnerablities

Almost every area of a web application, from configuration to data I/O, and from auuthentication to logging needs to be considered when looking at web security.

In general you need to be consider the following issues when developing your web application:

  * Identity spoofingyou need to prevent users from acting as if they were any other user, or assuming another user's identity. For more details, see Authentication for Web Applications and Session Management for Web Applications .

  * Data tamperingusers can change any data delivered to them and this can change client-side validation, GET data, POST data, cookies, HTTP headers, and so on. The application should not send data to the browser that is obtainable from within the browser itself. In addition, the application should carefully check any data received from the user to identify if it is sane and applicable. For more information, see Data I/O for Web Applications.

  * Elevation of privilegeif an application provides users and administrative roles, it is vital to ensure the users cannot elevate themselves to any higher privilege role, by ensuring all actions must be gated through an authorization matrix to ensure that only the right roles can access privileged functionality. For more information, see Authorization for Web Applications

  * Information disclosurethe browser cannot be trusted fully to adhere to no-caching policies that can be set by HTTP headers. It is therefore important to minimize the amount of information stored by a browser, just in case it leaks information that could be used by an attacker to learn more about the user or even become that user. For more information, see [Browser Security](browserSecurity.md "Web browsers are the clients in a web application, responsible for sending and receiving data to and from the server. The browser interprets and displays HTML, and makes use of interpreters for programming scripts such as JavaScript, PHP, and Flash. It is therefore vulnerable to attacks that intercept and read the data it sends, or cross-site scripting attacks such as site forgery.").

  * Denial of serviceapplications could be abused by a denial-of-service attack, in which requests claim expensive resources, thereby impairing service to other users. Such requests should be reserved for authorized users. See Authentication for Web Applications and Authorization for Web Applications

  * Repudiationapplications should have repudiation controls, such as web access logs and audit trails at every tier as well as a user context from top to bottom. Ideally the application should run as the user, but within Uniface this is not possible. See Logging and Auditing Web Applications

The following table shows the application areas that need to be considered in a web application, and the types of threats they are vulnerable to. The discussions of the security threats include information on how you can defend against them.

Table 1. Vulnerable Application Areas and Their Threats Vulnerable Application Area  |  Threats   
---|---  
Authentication for Web Applications | 

  * [Session Fixation](sessionFixation.md "Session fixation is a web security threat in which a users session ID is set to one known to an attacker.")
  * [Session Sidejacking](sessionSidejacking.md "Session sidejacking is a type of security threat in which an attacker hijacks a session by intercepting and reading network traffic between two parties to steal the session cookie.")
  * [Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.")
  * Identity Spoofing
  * Password Cracking

Authorization for Web Applications | 

  * Access to confidential data 
  * Data manipulation 
  * Execution of unauthorized commands 
  * Privilege escalation 

[Browser Security](browserSecurity.md "Web browsers are the clients in a web application, responsible for sending and receiving data to and from the server. The browser interprets and displays HTML, and makes use of interpreters for programming scripts such as JavaScript, PHP, and Flash. It is therefore vulnerable to attacks that intercept and read the data it sends, or cross-site scripting attacks such as site forgery.") | 

  * [Eavesdropping](eavesdropping.md "Eavesdropping is a web security threat in which intermediate servers or sniffer programs intercept and read HTTP data packets as they traverse intermediate servers en route to their destination.")
  * Data Leaks
  * [Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.")

Session Management for Web Applications | 

  * [Session Fixation](sessionFixation.md "Session fixation is a web security threat in which a users session ID is set to one known to an attacker.")
  * [Session Sidejacking](sessionSidejacking.md "Session sidejacking is a type of security threat in which an attacker hijacks a session by intercepting and reading network traffic between two parties to steal the session cookie.")
  * [Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.")

Data I/O for Web Applications | 

  * Interpreter Injection
  * [Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.")
  * Command execution (buffer overflow attacks)
  * Session replay

Web Application Configuration and Deployment | 

  * [Eavesdropping](eavesdropping.md "Eavesdropping is a web security threat in which intermediate servers or sniffer programs intercept and read HTTP data packets as they traverse intermediate servers en route to their destination.")
  * Password Cracking

Logging and Auditing Web Applications | 

  * Data Leaks
  * [Denial of Service Attack](denialOfServiceAttack.md "A denial of service attack attempts to make a computer resource unavailable to its intended users.")
  * Buffer overflow attacks to gain access to system-level details 

**Subtopics**

  * Authentication for Web Applications  
Authentication is intended to ensure that users (or computers) accessing the system or application are who they purport to be. Authentication systems range in strength from simple user and password validation to transaction signing.
  * Authorization for Web Applications  
Authorization ensures that users have appropriate privileges to perform actions or access resources.
  * Session Management for Web Applications  
Session management is intended to provide a robust and cryptographically secure association between authenticated users and their sessions. Using session management combined with secure HTTP (HTTPS), you can enforce authorization checks and prevent common attacks such as replay attacks, request forging, and man-in-the-middle attacks. 
  * Data I/O for Web Applications  
In web applications, it is possible for the client to tamper with data, so data from the client should never be trusted. Failure to properly validate input from the client or the environment is a security weakness. 
  * Web Application Configuration and Deployment  
When you deploy and configure the web application you need to ensure that the application is securely deployed. To do so, the default passwords and security mechanisms provided with Uniface must be changed and secured.
  * [Browser Security](browserSecurity.md)  
Web browsers are the clients in a web application, responsible for sending and receiving data to and from the server. The browser interprets and displays HTML, and makes use of interpreters for programming scripts such as JavaScript, PHP, and Flash. It is therefore vulnerable to attacks that intercept and read the data it sends, or cross-site scripting attacks such as site forgery.
  * Logging and Auditing Web Applications  
Auditing access and activity logs on a regular basis helps in detecting attempted or successful intrusions. If there has been unauthorized access of your web application, you need to be able to show the signs of intrusion and prove a user's actions. You should also minimize the information provided in error pages.