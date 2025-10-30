[📋 Table of Contents](../toc.md)

---

# Authentication for Web Applications

Authentication is intended to ensure that users (or computers) accessing the system or application are who they purport to be. Authentication systems range in strength from simple user and password validation to transaction signing.

Authentication helps to secure web applications by:

  * Associating a system identity with a user by means of a credential

  * Providing authentication controls based on the applications risk

  * Preventing attackers from accessing methods to attack the authentication system. 

Authentication is only as strong as your user management process. You should choose an authentication system appropriate to the value of your information or application. For example:

  * Simple username and password validation is suitable for low value systems

  * SMS challenge and response exchanges can be used in low value e-commerce systems 

  * Transaction signing is suitable for high value systems such as banking and trading systems. 

## Basic and Digest Authentication

Basic authentication sends the credentials in clear text format, so it should only be used in combination with HTTPS. 

![Note icon](../images/note_icon.gif)Note: If you switch to HTTP after doing HTTPS authentication, the user name and password will be transmitted in clear text with each request subsequent. 

An alternative to basic authentication is HTTP 1.0 digest authentication. It only obfuscates the password, making it possible to retrieve the password, so it should not be used.

HTTP 1.1 digest authentication makes use of a challenge response mechanism, which is reasonably safe for low value applications. For more information, see [Authentication for Uniface Web Applications](Authentication.md "When developing a web application, you need to consider how to protect the web side from unauthorized access, virus attack, information theft, and so on. The first line of defence is authentication.") and [Secure HTTP Connections (HTTPS)](secure_connection.md "A secure connection refers to an internet connection based on HTTPS, a security-enhanced variation of HTTP. With HTTPS, both the server and any potential clients use digital certificates to encrypt the data and validate the peers involved in the connection. Specify https:// in the URL of documents or web pages that are protected by a secure connection.").. 

![Note icon](../images/note_icon.gif)Note: Tomcat, the web server provided with Uniface, supports basic and digest authentication. For additional information about this subject and alternative authentication realms, consult the Tomcat documentation. (tomcat.apache.org) 

## Threats

Threats posed to authentication systems include:

  * [Session Fixation](sessionFixation.md "Session fixation is a web security threat in which a users session ID is set to one known to an attacker.")

  * [Session Sidejacking](sessionSidejacking.md "Session sidejacking is a type of security threat in which an attacker hijacks a session by intercepting and reading network traffic between two parties to steal the session cookie.")

  * [Cross-Site Scripting](crossSiteScripting.md "Cross-site scripting vulnerablities enable an attacker to trick the users browser into running code \(such as JavaScript, Java, Flash, ActiveX, or VBScript\) that is treated as trustworthy, thereby allowing the attacker to obtain a copy of the session ID or inject malicious code into web pages viewed by other users.")

  * Identity Spoofing

  * Password Cracking