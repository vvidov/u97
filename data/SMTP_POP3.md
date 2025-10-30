[📋 Table of Contents](../toc.md)

---

# SMTP and POP3 Email

Uniface provides support for sending and receving email using the SMTP and POP protocols.

SMTP (Simple Mail Transfer Protocol) is a TCP/IP protocol used in sending and receiving email. It is limited in its ability to queue received messages, so the the POP3 (Post Office ProtocolVersion 3) protocol is usually used to handle received mail. POP allows the user to save messages in a server mailbox and download them periodically to their client. Users typically use a program that uses SMTP for sending email, and POP3 for receiving messages that have been received on their behalf at their local server. 

Uniface client/server applications can send and receive mail using the UPOPMAIL component API. This is a Uniface service with operations that you can call to: 

  * Negotiate authentication to an SMTP server via a security driver

  * Connect and disconnect Uniface applications with SMTP and POP3 servers

  * Send email as plain text or HTML

  * Include file attachments or inline objects in the mail message

  * List messages and download them from the POP3 server

  * Delete mail messages from the POP3 server 

**Subtopics**

  * [Sending Email Messages](SendingEmailMessages.md)  
You can send MIME-compliant email messages by calling operations on the UPOPMAIL component.
  * [Retrieving Email Messages](RetrievingEmailMessages.md)  
You can retrieve MIME-compliant email messages by calling operations on the UPOPMAIL component.
  * Security Context for SMTP  
A security context is the complete security environment required for a secure connection to a mail server.

**Related Information**  

[UPOPMAIL](POPMAIL_componentIntro.md "UPOPMAIL is an internal component that provides operations for sending and receiving email using SMTP and POP3 servers.")

Security Drivers for SMTP Authentication