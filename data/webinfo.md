[📋 Table of Contents](../toc.md)

---

# $webinfo

Return or set information about the current web request. 

$webinfo("Channel") {= String} 

String = $webinfo("Channel")

## Arguments

  * Channelkeyword specifying a web information property or channel

  * Stringvalue associated with Channel

## Return Values

Table 1. Values Commonly Returned by $procerror Following $webinfo Value |  Error constant  |  Meaning   
---|---|---  
-31  |  <UGENERR_LICENSE> |  No license for requested action. Contact your Uniface representative.   
-250  |  <UWEBERR_SKELETON> |  Skeleton file not found or is incorrect.   
-251  |  <UWEBERR_OUTFILE> |  When $web="", the output file is not specified or is the same as the skeleton file.   
-252  |  <UWEBERR_IO> |  Output file could not be written.   
-253  |  <UWEBERR_IO_IMAGE> |  Image file could not be written.   
-254  |  <UWEBERR_ITERATION> |  Nested iteration over the same entity.   
  
## Use

Allowed in static and dynamic server page components.

## Description

The $webinfo function provides information about requests from a browser, UHTTP component, or other user agent to the server page. It is used to prepare information that is returned to the requester. This information is specified by a keyword that designates a channel of information. These channels function as the interface to the USYSHTTP component, which is responsible for communication between Uniface and the web server. 

Table 2. $webinfo Channels Keyword |  Direction |  Description  
---|---|---  
**Data Channels**. For more information, see $webinfo: Data Channels.  
INPUT |  IN |  Data received from the browser as part of an HTTP request for a server page component.  For static server pages, it consists of an associative list that may include input parameters provided as a query string, and is used by webget to load data into the current component.  For dynamic server pages, it consists of JSON-formatted data (DSP), and is used by webload to load data into the current component.  
PATHINPUT |  IN |  Associative list containing input parameters from a semantic URL (as opposed to a query string).   
DATA |  OUT |  JSON-formatted data sent to the browser. (DSPs only).   
OUTPUT |  OUT |  Data returned to the web browser by webgen. (USPs only)  
**DSP Output Channels**  
DEFINITIONS |  OUT |  Component definitions, such as properties, initial values and ValRep lists; filled by webdefinitions with the component definitions from the current component.   
JAVASCRIPT |  OUT |  JavaScript definitions. Populated by webdefinitions statement with the Uniface JavaScript definitions. (DSPs only)  
CSS |  OUT |  Cascading style sheet definitions. Populated by webdefinitions with Uniface CSS definitions. (DSPs only.)  
LAYOUT |  OUT |  HTML layouts sent to the Web browser. Populated by the weblayout statement. (DSP only).  
**Cookie Channels**. For more information, see $webinfo: Cookie Channels.  
COOKIESIN |  IN |  Associative list of cookies present in the request  
COOKIESOUT |  OUT |  Associative list of multiple, named cookies to be set in the response.  
USERCONTEXT |  OUT |  Associative list specifying information for a single, unnamed cookie.  
**HTTP Request and Header Channels**. For more information, see $webinfo: HTTP Header and Request Channels.  
HTTPREQUESTPARAMS |  IN |  Associative list of request parameters present in the request URL; it can include the entity names and occurrence IDs that are used by websetocc to set the current occurrence for the current component.   
HTTPREQUESTHEADERS |  IN |  Incoming HTTP headers from the browser, excluding cookie headers   
HTTPRESPONSEHEADERS |  OUT |  Returned HTTP headers, excluding cookie headers.   
**State and Status Channels**  
SESSIONCOMMANDS |  OUT |  Associative list of session commands and parameters. For more information, see $webinfo (SESSIONCOMMANDS).  
REQUESTCONTEXT |  INOUT |  Associative list of state information for the current HTTP request and response. For more information, see $webinfo (REQUESTCONTEXT).  
WEBSERVERCONTEXT |  OUT |  Associative list of server context properties. For more information, see $webinfo (WEBSERVERCONTEXT).  
STATUS |  OUT |  Status code for the response. The default is 200, but it can be set to something else. It is placed in the first line of the response sent to the browser.  
STATUSREASON |  OUT |  Default value placed in the first line of the response when the status code is 200.  
  
Version |  Change  
---|---  
9.4.01 |  Added channels: CSS, DATA, LAYOUT, DEFINITIONS, and JAVASCRIPT.  
9.5.01 |  Added SESSIONCOMMANDS and REQUESTCONTEXT channels  
9.7.01 |  Added PATHINPUT channel  
  
**Subtopics**

  * $webinfo: Cookie Channels  
Use these channels to set the properties of a cookie and write state information to a cookie. 
  * $webinfo: HTTP Header and Request Channels  
Use the HTTPRESPONSEHEADERSand HTTPREQUESTHEADERS channels of $webinfo to transfer HTTP protocol information between a browser and a server. The HTTPREQUESTPARAMS channel is used as input for the websetocc statement.
  * $webinfo: Data Channels  
The DATA, PATHINPUT, and INPUT, OUTPUT, channels of $webinfo carry the data requested or loaded into server pages. 
  * $webinfo (REQUESTCONTEXT)  
Get or set request context attributes.
  * $webinfo (SESSIONCOMMANDS)  
Use the SESSIONCOMMANDS channel to invoke session management API calls.
  * $webinfo (WEBSERVERCONTEXT)  
The WEBSERVERCONTEXT channel contains an associative list of properties that provide state information about the Uniface Server and the context in which it is running. 

**Related Information**  

webdefinitions

webgen

webget

webload

websave

UHTTP