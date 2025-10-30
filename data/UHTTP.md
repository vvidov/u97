[📋 Table of Contents](../toc.md)

---

# UHTTP

The Uniface UHTTP component is an HTTP client that is used for sending and receiving HTTP requests and responses. It provides operations for executing HTTP requests used for web applications and RESTful web services. 

You can use UHTTP operations to integrate communication with web sites, implement basic browser functionality, retrieve and store data in the cloud, and so on. The component signature is automatically available in Uniface, so you can create a new instance and activate its operations using handles. 

The UHTTP component's SEND operation enables you to invoke HTTP methods (such as GET, POST, PUT, HEAD and DELETE) by submitting an HTTP request to a URL. 

Other UHTTP operations enable you to prepare content and interpret responses, and to control the behavior of the SEND operation.

## Operations

The UHTTP component API provides the following operations: 

  * [SEND](SEND.md "Send an HTTP request.")send an HTTP request using the specified HTTP method, such as PUT or POST for file upload and GET for file download. 

  * [SET_FLAGS](SET_FLAGS.md "Set flags to control the behavior of the subsequent SEND operation.")set flags prior to a SEND instruction to determine how Uniface handles HTTP communication. For example, you can specify whether headers are sent with a download request, whether requests can be redirected, determine how the component responds to mismatched or expired certificates for HTTPS, or calculate content length. 

  * [SET_TIMEOUT](SET_TIMEOUT.md "Set the amount of time an HTTP request can take to complete.")set the amount of time an HTTP request can take to complete. 

  * WRITE_CONTENTappend a segment of data to the UHTTP's content buffer, which will be used by the SEND operation. It cannot be used in combination with the file operations, such as LOAD_FILE_CONTENTS.

  * [READ_CONTENT](READ_CONTENT.md "Obtain additional data from the last HTTP request. It cannot be used in conjunction with the file operations.")obtain additional data from the last HTTP request. It cannot be used in combination with the file operations, such as DUMP_FILE_CONTENTS.

  * [LOAD_FILE_CONTENTS](LOAD_FILE_CONTENTS.md "Load a file, or part of a file, into the body of an HTTP request in preparation for uploading to a REST-compliant API.")load a file, or part of a file, into the request body prior to calling SEND to upload the file.

  * [DUMP_FILE_CONTENTS](DUMP_FILE_CONTENTS.md "Declare the response to be destined for a file, or receive a file or a part thereof, in the body of a response as a download from a REST API.")create a local file by reading a response body containing the file, or a chunk of it. 

  * [GET_INFO](GET_INFO.md "Get information about the contents of the current file, either before or after the SEND operation.")if required, get information about the request body either before or after the SEND operation. This is most useful when the request body represents the current file, as there is no other way of getting the file length or range.

  * [CLOSE_FILE](CLOSE_FILE.md "Close the current file that was being used for chunked file transfer.")close the current file that was being used for chunked file transfer. 

## Configuring UHTTP

In the application assignment file, you can use settings and logicals to:

  * Configure a proxy server for HTTP transport. For more information, see [[PROXY_SETTINGS]](PROXY_SETTINGS_B7C51DA2329929B520427327E759A6DD.html "The \[PROXY_SETTINGS\] section is used to configure a proxy server for use by the UHTTP component.").

  * Configure the default authentication scheme used for SEND requests. For more information, see UHTTP_DEF_AUTH.

  * Set default Content-Type header to be added to POST requests (Windows only). For more information, see UHTTP_WPOST_FORM. 

![Note icon](../images/note_icon.gif)Note: The UHTTP component supports HTTPS data transport using libcurl. Local certificates must be stored in a ca-bundle.crt file, located in common\usys. For more information, see [Secure HTTP Connections (HTTPS)](secure_connection.md "A secure connection refers to an internet connection based on HTTPS, a security-enhanced variation of HTTP. With HTTPS, both the server and any potential clients use digital certificates to encrypt the data and validate the peers involved in the connection. Specify https:// in the URL of documents or web pages that are protected by a secure connection.").)

## Example: Using UHTTP

The following example shows how you can instantiate the UHTTP component and call its operations:

     variables
       handle  vUHTTP
       numeric vStatus
       string  vURI, vHeaders, vContent, vResponse, 
    endvariables
    newinstance "UHTTP", vUHTTP
    
    vURI = "
    
    ;Create list of headers 
    putitem/id vHeaders, "Content-Type", "application/xml; charset=UTF-8"
    putitem/id vheaders, "Accept-Charset", "ISO-8859-1 ; q = 0.4, UTF-16BE; q=0.9"
    
    ;Assemble content and assign to vContent ...
    ...
    
    ; Call the UHTTP.SEND operation
    vStatus = vUHTTP->SEND(vURI, "POST", "", "", vHeaders, vContent, vResponse)
    ...

**Subtopics**

  * UHTTP Headers for Character Set Encoding  
By default, the UHTTP component converts the content of an HTTP request to the character set specified by $SYS_CHARSET. However, it is possible to specify another character set, such as Unicode. 
  * [Authentication with UHTTP](UHTTP_Authentication.md)  
The UHTTP component is used to send requests to a web server, often via a proxy server. One or both servers may require user credentials to authenticate the request. 
  * [Binary File Transfers with UHTTP](UHTTP_BinaryFileTransfer.md)  
The Uniface UHTTP component provides enables you to transfer files for upload or download.
  * UHTTP and the TCP/IP Connection  
When transferring large amounts of data, for example, when uploading or downloading files, the UHTTP component enables you to optimize the TCP/IP connection. 
  * [CLOSE_FILE](CLOSE_FILE.md)  
Close the current file that was being used for chunked file transfer. 
  * [DUMP_FILE_CONTENTS](DUMP_FILE_CONTENTS.md)  
Declare the response to be destined for a file, or receive a file or a part thereof, in the body of a response as a download from a REST API.
  * [GET_INFO](GET_INFO.md)  
Get information about the contents of the current file, either before or after the SEND operation.
  * [LOAD_FILE_CONTENTS](LOAD_FILE_CONTENTS.md)  
Load a file, or part of a file, into the body of an HTTP request in preparation for uploading to a REST-compliant API.
  * [READ_CONTENT](READ_CONTENT.md)  
Obtain additional data from the last HTTP request. It cannot be used in conjunction with the file operations.
  * [SEND](SEND.md)  
Send an HTTP request.
  * [SET_FLAGS](SET_FLAGS.md)  
Set flags to control the behavior of the subsequent SEND operation. 
  * [SET_TIMEOUT](SET_TIMEOUT.md)  
Set the amount of time an HTTP request can take to complete. 
  * WRITE_CONTENT  
Append a segment of data to the UHTTP instances internal buffer prior to a SEND operation. It cannot be used in conjunction with the file operations.

**Related Information**  

[REST-Compliant Web Services](RESTfulServices.md "You can use the UHTTP component API to create and use REST-compliant web services.")

[Example: Chunked File Upload to OneDrive](OneDriveExampleUpload.md "This example demonstrates how to use the Uniface UHTTP component to upload a file to OneDrive by submitting a request to the OneDrive API.")