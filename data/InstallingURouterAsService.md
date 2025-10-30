[📋 Table of Contents](../toc.md)

---

# Installing the Uniface Router as a Service

On Microsoft Windows, Uniface automatically installs the Uniface Router as a service. You can install additional Uniface Routers as separate services.

On Microsoft Windows operating systems, you can use the /inst switch to install multiple Uniface Routers as separate services, each one registered with a unique service name. 

  1. From the command line, run the Uniface Router executable with the /inst option. For example: 
         
         urouter /inst=urouter96_2

Uniface defines the Uniface Router as a service in the Service Control Manager and defines a registry key.

![Note icon](../images/note_icon.gif)Note:  Both the definition and the key must be available for the urouter service to be started.

  2. Use the /show switch to verify that the registry key was correctly created during installation of the service. 
         
         urouter /show=urouter96_2

  3. Start the new urouter service. For example:
         
         C:\Windows\system32\net.exe start "urouter96_2"

  4. If there are problems, use the /rem switch to remove the definition and the registry key and return to a clean and consistent situation.
         
         urouter /rem=urouter96_2

Success or error messages for the /inst, /show or /rem switches are displayed directly on the command line. 

If errors occur and the Service Control Manager cannot start the urouter service, it creates a log file called urouterProcessId.log in the \bin directory where the urouter executable is located. (The normal Uniface Router log file, which is defined in $putmess_logfile, is not yet available when the service is started.) 

If you have defined the service to run under a specific user account, it may be located elsewhere.

If a log file cannot be created, Uniface tries to create it in the parent of the \bin directory. 

If the directories are read-only, no log file will be created.

By default, the urouter service is installed with restart options, so several log files may be created when the urouter service fails on each re-start. For more information, see [Configure Uniface Router Recovery](ConfigureURouterCrashBehavior.md "If the Uniface Router fails for some reason, it is automatically restarted.").

**Related Information**  

urouter

/inst

/rem

/show