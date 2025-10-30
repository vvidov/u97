[📋 Table of Contents](../toc.md)

---

# $webinfo: Data Channels

The DATA, PATHINPUT, and INPUT, OUTPUT, channels of $webinfo carry the data requested or loaded into server pages. 

## DATA

The DATA channel is used only in dynamic server pages (DSPs). It is used by both webload and websave to pass data between the server backend and browser frontend of a DSP component.

## PATHINPUT

The PATHINPUT channel is used in both dynamic and static server pages for RESTful URLs. For more information, see Uniface URL Format.

If the request was formatted as a RESTful URL, the PATHINPUT channel contains an associative list of input parameters. 

You can process the list in Proc before returning a response using websave (for DSPs) or webgen (for USPs).

## INPUT

The INPUT channel is used only for static server pages (USPs). 

It contains an associative list containing the input of the HTTP request. This is loaded into the static server page by the webget command. You can then process the list in Proc to extract the information needed to process the data and provide a response.

The content of the INPUT channel depends on the HTTP request type:

POST

For HTTP POST requests, the INPUT channel contains the data from the component. with the content type of the page as the key. This has the format: 

ContentType=BodyContent

  * ContentType must be a supported MIME text type, such as text/plain or application/json. For more information, see Supported Media Types.

  * BodyContent is the HTTP request body.

For example, if the Content-type header is MIME type "text/plain", and body content is a JSON string in UTF-8, the $webinfo("INPUT") will be:

     text/plain={ "id" : "n1", "name" : "foo" }

PUT

For HTTP PUT requests, the INPUT channel contains an associative list containing the contents of the query string (with querystring as the key), and the data from the component (with the content type of the page as the key). This has the format:

querystring=QueryParameterList;ContentType=BodyContent

  * QueryParameterList are query parameters in a format of Uniface sublist

  * ContentType must be a supported MIME text type, such as text/plain or application/json. For more information, see Supported Media Types.

![Note icon](../images/note_icon.gif)Note: If URL encoding has been specified in the HTTP header, the content type will not be used as a key.

  * BodyContent is the HTTP request body.

For example, consider a PUT request in which: 

  * The URL is 
  * ContentType is text/plain
  * BodyContent is a JSON string in UTF-8. 

The $webinfo("INPUT") will be

     querystring=param1=v1!;param2=v2;text/plain={ "id" : "n1", "name" : "foo" }

GET

For HTTP GET requests, the contents of the query string containing input parameters is put in the INPUT channel.

DELETE

For HTTP DELETE requests, the contents of the query string is put into the INPUT channel. The query string is used to identify the resource to delete.

## OUTPUT

The OUTPUT channel contains the data returned to the web browser from a static server page. Initially this is empty; it is populated by the webgen command. 

You can supply an HTML page from Proc, or manipulate this to return data of a supported MIME type. 

If a response needs to handle content type and data, you need to put Content-type=ContentType in the $webinfo("HTTPRESPONSEHEADERS") and the content data into $webinfo("OUTPUT"). 

**Related Information**  

Calling Operations on Static Server Pages

Supported Media Types