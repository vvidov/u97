[📋 Table of Contents](../toc.md)

---

# Debugging in a Web Environment

Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled. 

Instead, you can use the following methods to debug web applications:

  * Establish a connection between the Uniface application server process and the Uniface Debugger over TCP. For more information, see [Debugging a Web Application Over TCP](DebuggingWebApplicationOverTCP.md "You can debug a web application over TCP either remotely or locally. To do so, you need to start both the Uniface Server and the Uniface Debugger with the /deb command line switch specifying a common port number for the Uniface Debugger.").

![Tip icon](../images/tip_icon.jpg)Tip: This is the best approach to debug web applications. 

  * Start the Server Debugger from the Uniface program group. This attaches the Debugger to the web server.

You can also change some configuration settings for debugging purposes:

  * If you only need a Proc trace, use $PROC_TRACING and $PUTMESS_LOG_FILE in the assignment file of the application server. You can view the tracing result from the log file or in the browser. For more information, see Using Proc Tracing in a Web Application.

  * When debugging dynamic server pages, it can be helpful to set the $JSON_INDENT and $JSON_SHOWNAMES assignment settings to make the pages more human-readable. 

Browsers also have developer tools that can be used to monitor and debug JavaScript code execution. These are available from the browser's menu. For example:

  * Chrome Dev Tools

  * Firefox Developer Tools

  * Safari Web Development Tools

**Subtopics**

  * [Debugging a Web Application Over TCP](DebuggingWebApplicationOverTCP.md)  
You can debug a web application over TCP either remotely or locally. To do so, you need to start both the Uniface Server and the Uniface Debugger with the /deb command line switch specifying a common port number for the Uniface Debugger. 
  * Using Proc Tracing in a Web Application  
To get the Proc trace information, you can use $PROC_TRACING and $PUTMESS_LOG_FILE in the assignment file of the Uniface Server. You can view the tracing result from the log file or in the browser.

**Related Information**  

Configuring the Web Test Environment

Uniface Debugger

Web Application Error Pages