[📋 Table of Contents](../toc.md)

---

#  Verification for Web Services over HTTPS

Uniface uses the open-source libcurl library to implement HTTPS transport for both web services and the UHTTP component.

By default, when a web site or web service specifies the HTTPS protocol, Uniface performs both host and network server verification as part of setting up a secure connection. Client verification is optional.

![Note icon](../images/note_icon.gif)Note: You can turn off host or server verification. For the SOAP connector, you can use the ign connector option , or per component in the [SERVICES_EXEC] section. For the UHTTP component, you can use the SET_FLAGS operation. For more information, see SOAP Connector Options and SET_FLAGS.

## Host and Server Verification

In host verification, the host name that the client specifies for the location of the web site must be defined as the CN field (name field) in the certificate that the web server is using. No certificate at the client is required. Ignoring host verification is sometimes needed for self-signed certificates in the testing process.

In server verification (also known as peer verification), the client must trust the certification authority that issued the certificate that the web server is using. The client verifies the certificate sent from the server against the certificate from the certification authority, which is located in the client's local store of certificates. 

This local store is called ca-bundle.crt and must be present in the \usys directory. This local store has one or more certificates in PEM format (also known as base 64 encoded DER) as specified by RFC 1421. Each certificate is base-64 encoded and placed between the markers: 

     -----BEGIN CERTIFICATE-----
    -----END CERTIFICATE-----

Certificates are simply appended, one after the other in the ca-bundle.crt file. For more information, refer to the libcurl documentation (curl.haxx.se/libcurl/). Additional web server certificates can be added by opening the web site in a browser, viewing the certificate, and exporting it in PEM format (base 64 encoded DER).

![Note icon](../images/note_icon.gif)Note:  When host and/or server verification is disabled, the connection is still encrypted, but not necessarily secure. 

![Note icon](../images/note_icon.gif)Note: Certificates may expire over time, so periodic updates to ca-bundle.crt may be required.

## Client Verification

Client verification is similar to server verification, but in this case, it is the server that verifies the client. When negotiating the secure connection, the server asks the client to send a personal key. A personal key may be obtained when you purchase access to a web site or service. It uniquely identifies the client to the server by means of a private key.

The personal key should be stored in the personal.crt file in PEM format. This file must contain both the private key and the certificates in the certificate path that the key uses. The file may be located anywhere on the local file system, but should be made accessible to Uniface by setting its location in the [FILES] section of the assignment file. For example:

     [FILES]
    personal.crt       C:\MyDocs\personal.crt

![Note icon](../images/note_icon.gif)Note: Uniface supports call-out to web services that require client verification, but it cannot directly import a WSDL file from a site that needs a private key. Instead, you must download the WSDL file to the local file system, and import it from there.

To convert a jks (Java keystore) file you can use the keytool command line utility delivered with Java 1.6 or a similar tool (such as a freeware KeyTool GUI for keytool). 

Common keytool commands:

  * To find the key alias name:
        
         keytool -list -keystore keystore.jks

  * To convert to key to PKCS12 format:
        
         keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -deststoretype PKCS12
        -srcalias PrivateKeyAliasName

  * To check the PKCS12 keystore is:
        
         keytool -list -keystore keystore.p12 -storetype
        PKCS12

  * To convert one private key with certificate chain from a p12 (PKCS12) or pfx file to PEM format, you can use the openssl toolkit. The command for this is:
        
         openssl pkcs12 -in keystore.p12 -out key.pem -nodes

This will create the readable PEM text file with the following markers:

    * For the private key it self
          
           -----BEGIN PRIVATE KEY-----
           -----END PRIVATE KEY-----

    * For each certificate in the certification path
          
           -----BEGIN CERTIFICATE-----
          -----END CERTIFICATE-----

This file can be then used as the personal.crt file for SOAP call-out.