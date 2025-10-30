[📋 Table of Contents](../toc.md)

---

# Test Server Page

Enter the URL you want to use to test the current server page, or append operation and parameter information to the default test URL. 

If you have specified a test URL in the Define Component Editor Properties form, URL displays this URL with the name of the current server page appended. 

If you want to specify an operation or parameters that you want to test, you can also append these to the displayed URL. The format of the test URL is as follows: 

If you have not specified a default test URL, you can enter the test URL in this field. 

## How to

[Configuring the Web Test Environment](Testing_Server_Pages_in_UDE.md "Uniface provides a default web environment that allows you to test your web applications in the Uniface Development Environment. This is automatically configured for the installation, but if you have configured the Development Environment differently, you can configure it to match your environment and preferences.")

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")

[Using Proc Tracing in a Web Application](Edit_triggers_for_debugging_Web_appl.md "To get the Proc trace information, you can use $PROC_TRACING and $PUTMESS_LOG_FILE in the assignment file of the Uniface Server. You can view the tracing result from the log file or in the browser.")

[Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.")