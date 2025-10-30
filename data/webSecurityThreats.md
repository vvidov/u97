[📋 Table of Contents](../toc.md)

---

# Web Security Threats and Defenses

Threats to web applications can take many forms, and affect multiple areas of the application. The topics in this section describe those threats in mor detail and suggest ways in which you can defend against them.

Common Threats  | Application Area   
---|---  
Buffer overflow attacks | Data I/O for Web Applications Logging and Auditing Web Applications  
[Denial of Service Attack](denialOfServiceAttack.md "A denial of service attack attempts to make a computer resource unavailable to its intended users.") | Logging and Auditing Web Applications  
[Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.") | Authentication for Web Applications [Browser Security](browserSecurity.md "Web browsers are the clients in a web application, responsible for sending and receiving data to and from the server. The browser interprets and displays HTML, and makes use of interpreters for programming scripts such as JavaScript, PHP, and Flash. It is therefore vulnerable to attacks that intercept and read the data it sends, or cross-site scripting attacks such as site forgery.") Data I/O for Web Applications Session Management for Web Applications  
Data Leaks | Logging and Auditing Web Applications  
Data Leaks | [Browser Security](browserSecurity.md "Web browsers are the clients in a web application, responsible for sending and receiving data to and from the server. The browser interprets and displays HTML, and makes use of interpreters for programming scripts such as JavaScript, PHP, and Flash. It is therefore vulnerable to attacks that intercept and read the data it sends, or cross-site scripting attacks such as site forgery.")  
[Eavesdropping](eavesdropping.md "Eavesdropping is a web security threat in which intermediate servers or sniffer programs intercept and read HTTP data packets as they traverse intermediate servers en route to their destination.") | [Browser Security](browserSecurity.md "Web browsers are the clients in a web application, responsible for sending and receiving data to and from the server. The browser interprets and displays HTML, and makes use of interpreters for programming scripts such as JavaScript, PHP, and Flash. It is therefore vulnerable to attacks that intercept and read the data it sends, or cross-site scripting attacks such as site forgery.") Web Application Configuration and Deployment  
Identity Spoofing | Authentication for Web Applications  
Interpreter Injection | Data I/O for Web Applications  
Password Cracking | Authentication for Web Applications Web Application Configuration and Deployment  
[Session Fixation](sessionFixation.md "Session fixation is a web security threat in which a users session ID is set to one known to an attacker.") | Authentication for Web Applications Session Management for Web Applications  
Session replay | Data I/O for Web Applications  
[Session Sidejacking](sessionSidejacking.md "Session sidejacking is a type of security threat in which an attacker hijacks a session by intercepting and reading network traffic between two parties to steal the session cookie.") | Authentication for Web Applications Session Management for Web Applications  
  
  * Access to confidential data 
  * Data manipulation 
  * Execution of unauthorized commands 
  * Privilege escalation 

| Authorization for Web Applications  
[Cookies Containing Sensitive Data](sensitiveCookies.md "Cookies are vulnerable to man-in-the middle attacks if their secure attribute does not match the session connection \(HTTP or HTTPS\).") | Session Management for Web Applications  
  
**Subtopics**

  * [Cross-Site Scripting](crossSiteScripting.md)  
Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code (such as JavaScript, Java, Flash, ActiveX, or VBScript) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users. 
  * [Cross-Site Request Forgery](crossSiteRequestForgery.md)  
Cross-site request forgery (also known as CSRF or XSRF), is a type of the web site attack in which a malicious script or URL sends an HTTP request to an external site for which the user is currently authenticated. 
  * Data Leaks  
Data leaks can result from incorrectly specified cookies, unverified client input, and verbose error messages.
  * [Denial of Service Attack](denialOfServiceAttack.md)  
A denial of service attack attempts to make a computer resource unavailable to its intended users. 
  * [Eavesdropping](eavesdropping.md)  
Eavesdropping is a web security threat in which intermediate servers or sniffer programs intercept and read HTTP data packets as they traverse intermediate servers en route to their destination.
  * Identity Spoofing  
Identity spoofing, or IP address spoofing, occurs when an attacker determines the IP address of a network, computer, or network component, and uses it to gain access or submit data under that identity, without being authorized to do so.
  * Interpreter Injection  
Interpreter injection attacks send malicious code that is intended for execution by one of the interpreters that web applications use, both on the server side and in the browser. Common injection attacks include SQL injection, JavaScript injection, HTTP response splitting, and parameter manipulation.
  * Password Cracking  
When trying to crack user passwords, attackers can resort to geussing, dictionary attacks, and brute force attacks.
  * [Session Fixation](sessionFixation.md)  
Session fixation is a web security threat in which a users session ID is set to one known to an attacker. 
  * [Session Sidejacking](sessionSidejacking.md)  
Session sidejacking is a type of security threat in which an attacker hijacks a session by intercepting and reading network traffic between two parties to steal the session cookie.
  * [Cookies Containing Sensitive Data](sensitiveCookies.md)  
Cookies are vulnerable to man-in-the middle attacks if their secure attribute does not match the session connection (HTTP or HTTPS).