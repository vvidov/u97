[📋 Table of Contents](../toc.md)

---

# Implementing an OS Service

Uniface enables you use an operating system service to send commands and return output from an operating system.

To create and use an OS service:

  1. Create a signature for an operating system service with the Implementation Type set to Operating System Command. 

Two default, non-editable operations are available, COMMAND and COMMANDOUT.

  2. In the calling component, call the OS service using the activate statement. 

For example, if you created a component called OSUNIX:
         
         activate "OSUNIX".COMMAND("at -fm myscript now")
         activate "OSUNIX".COMMANDOUT("ls -l mydir", $LISTING$)

Output is passed to the $LISTING$ variable.

  3. In your applications assignment file, specify a path that directs the operating system component to the operating system server.

For example:
         
         [PATHS]
         $SERVER1:=TCP:PHOENIX|leda|?|CSV
         
         [SERVICES_EXEC]
         OSUNIX.SVC=$SERVER1:OSUNIX.SVC

**Related Information**  

[Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")

[[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.")

Operating System Commands