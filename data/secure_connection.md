[📋 Table of Contents](../toc.md)

---

# Secure HTTP Connections (HTTPS)

A secure connection refers to an internet connection based on HTTPS, a security-enhanced variation of HTTP. With HTTPS, both the server and any potential clients use digital certificates to encrypt the data and validate the peers involved in the connection. Specify https:// in the URL of documents or web pages that are protected by a secure connection.

Because HTTPS and HTTP are different protocols using different ports, you can provide both a secure and non-secure connection to the same HTTP server environment. As a result, you can choose to provide some information to all users using no security, and secure only specific information that needs to be secured. This is how a retail company on the Internet can allow users to look through the merchandise without security, but then fill out order forms and send their credit card numbers using security.

To establish a secure connection to HTTPS sites and services, you must first add the certificate information into a file called ca-bundle.crt, located in the common\usys directory.

Both UHTTP component and SOAP connector use ca-bundle.crt as the local certificate store.

For detailed information about server certificates, refer to <

**Subtopics**

  * [Verification for Web Services over HTTPS](HTTPS_Verification.md)  
Uniface uses the open-source libcurl library to implement HTTPS transport for both web services and the UHTTP component.

**Related Information**  

UHTTP

[Configuring the SOAP Connector](ConfigureUNIFACEforWSCallOut.md "To use Uniface functionality for web services call-out, you need to choose a Uniface SOAP connector and configure it.")

SOAP Connector