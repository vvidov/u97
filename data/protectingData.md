[📋 Table of Contents](../toc.md)

---

# Protecting Your Data

Sensitive data needs to be protected against attacks and theft from unauthorized parties. Uniface provides a variety of ways in which to do this.

Uniface provides a variety of tools and techniques for protecting your data, including:

  * $encode and $decode Proc functions, which you can use to: 

    * Encrypt confidential data such as credit card numbers or passwords using a variety of commonly used algorithms, including cryptographic hash functions, hash message authentication codes (HMAC), RSA, DSA, and block ciphers. 

    * Encrypt data before storing it in a database and decrypt it retrieving the data.

    * Create and verify digital signatures for authentication to ensure the data integrity and authenticity of data. 

  * HTTPS support for web applications, web services, and SOAP communication. For more information, see [Verification for Web Services over HTTPS](HTTPS_Verification.md "Uniface uses the open-source libcurl library to implement HTTPS transport for both web services and the UHTTP component.") and Secure HTTP Connections (HTTPS).

  * Customizable security drivers. Security drivers for client/server encode and decode connect messages and message header data that are exchanged between the Uniface client and Uniface Router. Security drivers for SMTP Authentication negotiate SMTP authentication via a Simple Authentication and Security Layer (SASL) mechanism. For more information, see Security Drivers for SMTP Authentication.

  * Encrypt and Decrypt triggers which you can use to encrypt and decrypt data when it is stored and retrieved from a database. For more information, see [Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.") and [Decrypt](Decrypt.md "Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems.").

  * Pathscrambler utility to encode user names and passwords in assignment files. For more information, see [Pathscrambler](Pathscrambler.md "The Pathscrambler is command-line utility for encrypting sensitive information and values in assignment files and login strings. These may be used in assignment files, servlet settings, the open Proc statement, and the /log \(login\) command line switch. Uniface automatically decrypts any data that has been encrypted with the Pathscrambler.").

  * 3GL encryption functions for use in C and C++ components that integrate with Uniface. For more information, see [3GL Encryption Functions](EncryptionFunctions.md "The encryption functions used by the security driver are delivered with the Uniface 3GL libraries.").

  * Built-in protection and encryption. For example, Uniface protects non-editable fields in web applications using a salted MD5 hash. 

Web applications require even more security measures. For more information, see Web Security Guidelines.

**Subtopics**

  * [Pathscrambler](Pathscrambler.md)  
The Pathscrambler is command-line utility for encrypting sensitive information and values in assignment files and login strings. These may be used in assignment files, servlet settings, the open Proc statement, and the /log (login) command line switch. Uniface automatically decrypts any data that has been encrypted with the Pathscrambler.
  * [Cryptography Support](cryptographySupport.md)  
Uniface supports common cryptographic algorithms for encryption and digital signatures. These include hash values, HMAC codes, block ciphers, RSA, and DSA. 
  * Security Drivers for SMTP Authentication  
Uniface provides security drivers for some SASL (Simple Authentication and Security Layer) mechanisms for SMTP authentication. You can create your own implementations of SASL authentication mechanisms using the Security Driver API. 
  * Secure HTTP Connections (HTTPS)  
A secure connection refers to an internet connection based on HTTPS, a security-enhanced variation of HTTP. With HTTPS, both the server and any potential clients use digital certificates to encrypt the data and validate the peers involved in the connection. Specify https:// in the URL of documents or web pages that are protected by a secure connection.
  * Web Security Guidelines  
Web applications present developers with more security challenges than a desktop or client/server application. Application and network security can no longer be treated as separate realms, and web applications are responsible for maintaining user state and addressing the many security threats that arise out of the open nature of the web.

**Related Information**  

[$encode](encode.md "Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.")

[$decode](decode.md "Decrypt or decode data, or verify a message by means of a digital signature.")