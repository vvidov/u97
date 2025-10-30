[📋 Table of Contents](../toc.md)

---

# Calling Operations on Static Server Pages

You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.

## Calling an Operation Using the <form> Action Attribute

The <form> tag of a static server page has an action attribute (Action URL) that specifies the URL to which data in the browser is sent. By default, this attribute specifies the name of the current server page. For example:

     <form method="POST" action="my_usp"...

When the data is submitted from the browser to the server, the Execute trigger of the specified server page is called.

To call a specific operation on a server page instead of the Execute trigger, edit the action attribute:

  1. In the Server Page Layout Editor, double-click the <form> tag or choose Form Properties from the pop-up menu.

  2. Specify an operation in the Action URL field using the following syntax: 

ServerPageName.OperationName

For example, `my_usp.myop`.

You can also edit the Action URL property in the HTML Source Editor of the Server Page Layout Editor.

The first time a server page (my_usp) is called, some data needs to be initialized. Later, when the page is submitted to the server, the data initialization is not required. In this case, you can put the data initialization code in the Execute trigger, and define an operation to handle subsequent submissions.

For example, the operation later is defined as:

     operation later
    webget
    webgen
    end

Specify the operation in the action attribute of the <form> tag:

     <form method="POST" action="my_usp.later" .....>

The code in the Execute trigger is executed only once. For the subsequent submit actions, the operation later is called instead of the Execute trigger.

## Calling an Operation From a URL

To call an operation from a URL, use the following syntax (assuming the Uniface default Web deployment environment):

 | {?QueryString}}

  * HostServerIP address or domain name of the machine where the WRD servlet is running 

  * unifacevirtual directory containing the web application's configuration file,web.xml, which contains the servlet definitions and their startup parameters

  * wrdUniface servlet for brokering requesting between the web server and the Uniface Web Application Server (WASV). The Web Request Dispatcher (WRD) handles requests for dynamic and static server pages. 

  * StaticServerPagename of a static server page 

  * PublicOperationname of an operation that does not have parameters defined in the signature.

  * PathInputoptional; string of input parameters in the form:

Value{/Value}

The PathInput is used for semantic URLs. Input path parameters are put into the PATHINPUT channel of $webinfo.

  * QueryStringoptional; string of input parameters in the form: 

Key=Value{&Key=Value}

The list can contain key=value pairs or value-only parameters but not both. The QueryString is used in non-semantic URLs. 

For dynamic server pages, the parameters are put in the HTTPREQUESTPARAMS channel of $webinfo.

For static server pages, they are put into the INPUT channel of $webinfo.

![Note icon](../images/note_icon.gif)Note: Operations called from a URL cannot have parameters defined in their signatures. If you need to pass parameters, use $webinfo to read the parameters from the PATHINPUT or INPUT channels. 

For non-semantic URLs, it is preferable for InputData to contain an associative list of name=value pairs, using getitem/id to get the value using the name, and putitem/id to set the value. The model entity PERSON contains fields NAME and COUNTRY. A server page including the entity PERSON has an operation find

    operation find
    variables
     string vInput
    endvariables
    
    webget
    vInput = $webinfo("input")
    if(vInput = "")
      retrieve/e "PERSON"
    else
      getitem/id NAME.PERSON, vInput, "name"
      getitem/id COUNTRY.PERSON, vInput, "country"
      retrieve/e "PERSON"
    endif
    
    webgen

When the server page is started with the following URL:

it retrieves the person matching the name and the country. 

![Graphical content.](../images/callOperationFromURL.jpg)