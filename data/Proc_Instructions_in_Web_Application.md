[📋 Table of Contents](../toc.md)

---

# Proc for Static Server Pages

Several Proc instructions are specific to web applications, and some other Proc instructions behave differently in web applications or are inapplicable.

Table 1. Proc for USPs Proc Instruction |  Explanation  
---|---  
reconnect |  Reconnects data loaded from an XML stream with the occurrences in a database or component. It can check whether a field is read-only, and if it is, ignores user modifications and restores the field value from the database. For more information, see reconnect.  
webdefinitions |  Use the current component to load channels in $webinfo. For more information, see webdefinitions.  
webgen |  Creates an HTML document from the USP definition as an HTTP response to an HTTP request. For more information, see webgen.  
webget |  Loads data from an HTML request into the current server page. Validates database fields. Activates the Detail trigger of the submitted button if there is one. For more information, see webget.  
$user |  Returns the user name used to log on to the Web application. For more information, see [$user](user.md "Return the user name used to log on to a path.").  
$password |  Return the password used to log on to the Web application. For more information, see [$password](password.md "Return the password used to log on to the path.").  
$web |  Checks if the current component was started in a Web context. For more information, see [$web](web.md "Return an indication of whether the current application was started by the Web Request Dispatcher or JTi.").  
$webinfo |  Accesses objects loaded from the HTTP request and all the Web server variables. For more information, see [$webinfo](webinfo.md "Return or set information about the current web request.").  
  
When used with the authorization mechanism, $user and $password can be used at the application level for security checking. They can also be used in state management, for example, to identify state information stored in a file or in a database table.

In static server pages, webget, $webinfo, and webgen are used for processing each HTTP request. $webinfo must be used after webget, otherwise there are no objects to be retrieved.

Table 2. Proc that Behaves Differently in Web Applications Proc Instruction |  Explanation  
---|---  
edit |  Equivalent to a webget followed by a webgen. For more information, see [edit](edit.md "Display the component in preparation for user input.").  
fileload/web |  Load files that are uploaded via the browser. For more information, see [fileload](fileload.md "Copy the contents of the specified file into the specified field or variable.").  
putmess |  Append the message in the message frame and write the message to the log file, if the assignment setting $PUTMESS_LOG_FILE is set. For more information, see [putmess](putmess.md "Append text to the message frame.").  
$fieldproperties |  Apply style formatting to specific fields. For more information, see [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").  
$formtitle |  Set the web page title displayed in the browsers window title bar. For more information, see [$formtitle](formtitle.md "Return or set the window title bar of a form.").  
$putmess |  Insert the contents of the message frame into the HTML page. For more information, see [$putmess](putmess.md "Return or set the contents of the message frame.").  
$text |  Insert a message into the HTML page. For more information, see [$text](text.md "Return the text of a message or help text.").  
  
## Proc Inapplicable in Web Applications

The following types of Proc instruction are inapplicable to web and mobile applications:

  * Instructions related to component types other than the server page. For example, $lines is only for report components, $GUI and $interactive are only for client/server components. 

  * Instructions that are specific to an object that is not supported in server pages. For example, $hide and $inlinemenu are menu-related instructions. Menus are not supported in server pages. 

  * Instructions that require some interaction from the user or interactive context to process. For example, askmess or $next. Consider the following code: 
        
        askmess "Continue?", "Yes,No"
        if($status = 1)
           webgen
        else
           putmess "The user doesnt want to continue."
        endif

Before the askmess returns a value in $status, it needs a `Yes` or `No` answer from the user. However, the server page waits for the completion of the askmess before it generates a HTML page to the browser. Therefore, it is impossible to get the answer from the end user. The server page waits at this point until the process is terminated by time out. Proc instructions such as $next need an interactive context such as the current occurrence. Such a context disappears when a button is clicked to submit the web page. 

All other Proc instructions can be used in dynamic server pages. For example, all the controlling and calculating instructions, such as if, $sin, $date and so on, work in any type of application, including web and mobile applications.

**Related Information**  

[Proc for Dynamic Server Pages](procInDsps.md "Some Proc instructions are specific to web applications \(including static server pages\). There are also some that are unique to dynamic server pages. They are used to read data into the component, and generate responses to be sent to the client, and to activate Proc modules on the client or the server.")