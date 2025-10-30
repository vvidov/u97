[📋 Table of Contents](../toc.md)

---

# HTTP Headers

In simplest form, an HTTP request is a URL to which a message is sent. The URL identifies a particular resource and the message consists of a number of headers that describe the body of the message, followed by the message body. A response has the same structure.

HTTP headers are used to transfer HTTP protocol information between the HTTP client and the HTTP server. The headers are sent as part of each HTTP request and response, and contain HTTP protocol information about the user agent, the request, and the response.

An HTTP request may be for a resource (such as an HTML page or a file) or an instruction to perform some type of action. The response will contain the requested resource and status information about the request. 

Each request message consists of a request line, a number of headers, and an optional message body. Similarly, each response consists of a status line, a number of headers, and an optional message body. 

Uniface provides Proc functions to read and write HTTP headers. You can read the HTTP request headers using $webinfo("httprequestheaders"). You can set the HTTP response header using $webinfo("httpresponseheaders"). 

## Creating Response Headers

When Uniface sends a response to the HTTP client, it puts all formatted HTTP headers from the HTTPRESPONSEHEADERS in front of the response page, and puts the status code and reason ($webinfo("status") and $webinfo("statusreason")) in the first line of the response page. 

By default, the following HTTP headers are sent: 

  * Mimetype=text/html
  * Expires=0 
  * Cache-Control=no-cache 

By controlling HTTP headers you can influence the behavior of web pages in a client browser. For example, you can use HTTP headers to do the following: 

  * Target a window instead of a frame 

  * Influence the way a document is cached on the web browser or proxy server 

  * Set individual expiration times for documents (specific cache-control) 

  * Redirect pages using Proc instead of static HTTP (equivalent tags) 

  * Define a logon dialog. 

## Example: Display an Authentication Dialog Box upon Logon

This example shows how to create a dynamic pop-up logon box in a browser using a HTTP response header. 

  * The numeric component variable called vAttempts holds the number of times that the user tries to log on. If the user tries 3 times to logon using wrong logon information, a page with unauthorized information appears to the user.

  * The server page property State Managed by is set to Cookie. The cookie stores the state of the component variable vAttempts

The following code checks the value of the vAttempts variable and if it exceeds 3, it displays a popup with an HTTP error

     ;Execute trigger
    webget
    if($user !="correct-user" | $password != "password-for-the-correct-user")
       $vAttempts$=$vAttempts$+1 
       ; pop-up a logon box, 
       $webinfo("httpresponseheaders")="%\
          WWW-Authenticate: basic realm=%%"Administrator log-in(%%$tries$%%%)%%";%\
          Expires=0;Cache-Control=no-cache"
       $webinfo("status")="401"
       $webinfo("statusreason")="Unauthorized"
       $webinfo("output")="<html><title>401 - Unauthorized</title>%\
          <body><h1>401- Unauthorized to view this page</h1></body></html>"
    else
       $vAttempts$=0
       webgen
    endif

![Note icon](../images/note_icon.gif)Note: The correct-user and the password-for-the-correct-user are only for demonstration purposes. 

**Related Information**  

[$webinfo: HTTP Header and Request Channels](webinfo_HttpHeaders.md "Use the HTTPRESPONSEHEADERSand HTTPREQUESTHEADERS channels of $webinfo to transfer HTTP protocol information between a browser and a server. The HTTPREQUESTPARAMS channel is used as input for the websetocc statement.")