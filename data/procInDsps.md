[📋 Table of Contents](../toc.md)

---

# Proc for Dynamic Server Pages

Some Proc instructions are specific to web applications (including static server pages). There are also some that are unique to dynamic server pages. They are used to read data into the component, and generate responses to be sent to the client, and to activate Proc modules on the client or the server. 

Table 1. Web- and DSP-Specific Proc Instructions Proc Instruction |  Explanation  
---|---  
callfieldtrigger |  Explicitly calls a named trigger (Detail, Help, Menu, or an extended trigger) for the specified field. For more information, see [callfieldtrigger](calltrigger.md "Explicitly calls a Detail, Help, Menu, or an extended trigger on a field.").  
javascript, endjavascript |  Defines a block of JavaScript code in a weboperation or webtrigger. For more information, see [javascript](javascript.md "Define a JavaScript block in a client-side trigger or operation.").  
reconnect |  Reconnects data loaded from an XML stream with the occurrences in a database or component. It can check whether a field is read-only, and if it is, ignores user modifications and restores the field value from the database. For more information, see reconnect.  
scope |  Specifies the data that is to be included in a dynamic request-response exchange. For more information, see scope.  
web |  Determines whether the trigger or operation in which the web statement is used can be called from a web browser in a dynamic request-response exchange. For more information, see [web](web.md "Determines whether the trigger or operation in which the web keyword is used can be called from a web browser in a dynamic request-response exchange.").  
webactivate |  Sends an instruction to the browser to invoke an operation that has no parameters. For more information, see webactivate.  
webdefinitions |  Use the current component to load channels in $webinfo. For more information, see webdefinitions.  
weblayout |  Retrieves the layout of the server page component and makes it available in the $webinfo("output") channel. For more information, see weblayout.  
webload |  Loads data from a JSON stream into a component. For more information, see webload.  
webmessage |  Displays a message in a dialog box in the browser. For more information, see webmessage.  
weboperation |  Defines an operation that will be executed on the client browser. For more information, see weboperation.  
websave |  Creates a JSON stream from the data in a component. For more information, see websave.  
websetocc |  Gets a list of entity names and occurrence ids from httprequestparams channel of $webinfo, and sets the current occurrence according to this list. For more information, see websetocc.   
webtrigger |  Defines a trigger that will be executed on the client browser. For more information, see webtrigger.  
$user |  Returns the user name used to log in to the application.For more information, see [$user](user.md "Return the user name used to log on to a path.").  
$password |  Return the password used to log in to the application. For more information, see [$password](password.md "Return the password used to log on to the path.").  
$web |  Checks if the current component was started in a web context. For more information, see [$web](web.md "Return an indication of whether the current application was started by the Web Request Dispatcher or JTi.").  
$webinfo |  Accesses objects loaded from the HTTP request and all the web server variables. For more information, see [$webinfo](webinfo.md "Return or set information about the current web request.").  
  
When used with the authorization mechanism, $user and $password can be used at the application level for security checking. They can also be used in state management, for example, to identify state information stored in a file or in a database table.

The weblayout, webdefinitions and websave instructions are used to populate the $webinfo channels with layout, component definitions, and data. 

Table 2. Proc that Behaves Differently in Web Applications Proc Instruction |  Explanation  
---|---  
edit |  Ignored in dynamic server pages. For more information, see [edit](edit.md "Display the component in preparation for user input.").  
fileload/web |  Load files that are uploaded via the browser. For more information, see [fileload](fileload.md "Copy the contents of the specified file into the specified field or variable.").  
$fieldproperties |  Apply style formatting to specific fields. For more information, see [$fieldproperties](fieldproperties.md "Return or set the current widget properties of an instance of a field.").  
$occproperties |  Apply style formatting to specific occurrences. For more information, see [$occproperties](occproperties.md "Return or set the properties of an occurrence.").  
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