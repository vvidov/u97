[📋 Table of Contents](../toc.md)

---

# $webinfo: HTTP Header and Request Channels

Use the HTTPRESPONSEHEADERSand HTTPREQUESTHEADERS channels of $webinfo to transfer HTTP protocol information between a browser and a server. The HTTPREQUESTPARAMS channel is used as input for the websetocc statement.

$webinfo("HTTPRESPONSEHEADERS") {= Response} 

Request = $webinfo("HTTPREQUESTHEADERS")

Parameters = $webinfo("HTTPREQUESTPARAMS")

## Parameters

  * HTTPRESPONSEHEADERSreturned HTTP headers, excluding cookie headers. 

  * HTTPREQUESTHEADERSincoming HTTP headers from the browser, excluding cookie headers 

  * HTTPREQUESTPARAMSincoming parameters present in the request URL

## HTTPREQUESTPARAMS

The HTTPREQUESTPARAMS channel contains an associative list of request parameters present in the request URL. It can include the entity names and occurrence IDs that are used by websetocc to set the current occurrence for the current component. 

It contains an associative list of request parameters present in the request URL: 

ParameterName1 = Value1 ; ParameterName2 = Value2... 

These parameters contain the entity names and occurrence IDs that are used by websetocc to set the current occurrence for the current component. 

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

HTTP Headers