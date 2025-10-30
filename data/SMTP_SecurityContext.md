[📋 Table of Contents](../toc.md)

---

# Security Context for SMTP

A security context is the complete security environment required for a secure connection to a mail server.

It is established by calling the SetSecurity operation of the UPOPMAIL component. Each call to SetSecurity adds a security driver to the security context in a queue. 

When a connection is established to an SMTP server, each security driver is called in turn to establish the security context. In most cases, only one security driver is required in the security context. For example, if two calls are made to SetSecurity specifying the NTLM security driver, the NTLM authentication is attempted twice and will fail. 

However, some security mechanisms may allow multiple drivers in the security context. When establishing and removing a security context with multiple drivers, note that: 

  * When establishing a context, drivers are called in the order they were added to the context. When removing a context, drivers are called in reverse order. 

  * When establishing a context, if one driver in the security context returns an error, the process stops and drivers that have already done their opening protocol are called to perform their closing protocol. When removing a context, errors are effectively ignored and each driver is called. 

**Related Information**  

Security Drivers for SMTP Authentication

[UPOPMAIL](POPMAIL_componentIntro.md "UPOPMAIL is an internal component that provides operations for sending and receiving email using SMTP and POP3 servers.")

[SetSecurity](SetSecurity.md "Defines a driver for the security context for sending mail messages to an SMTP server.")

[GetSecurity](GetSecurity.md "Returns information about the security drivers that make up the current security context.")