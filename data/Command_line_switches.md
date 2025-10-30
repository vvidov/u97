[📋 Table of Contents](../toc.md)

---

# Command Line Switches

When you start a Uniface application or server, you can optionally supply parameters and qualify the session using command line switches. The switches can be used to compile objects, start a utility, provide information on the location of files, apply operating constraints, and so on. They remain in effect for the duration of that application session.

Some switches can take one or more additional subswitches. Subswitches have no meaning if they are entered without the accompanying switch. 

  * When you combine command line switches and subswitches, these must appear on the command line _before_ any parameters. 

  * Command line switches and subswitches are normally separated by spaces, but this is not required. However, if spaces are omitted, a switch that can take a value cannot be followed by another switch. 

For example, the following argument strings are not allowed and /bat will not be recognized because /pri and /deb can take values (even if /deb  does not in this case)

/pri=63/bat 

/deb/bat 

A switch that cannot take a value can be followed, without a space, by another switch in the same command line argument string. For example, /rma/bat

  * Wherever a _DateTime_ parameter appears, it should have the following format: 

dd-mm-yyyy:hh:nn:ss

All the separators are optional; all the digits must be present. 

![Note icon](../images/note_icon.gif)Note:  Some command line switches recognize a limited set of wildcards in parameters. Also, some information provided with parameters can be misunderstood by your operating system. For more information, see Wildcards in Parameters.

Command line switches can have an alternate name but both names have the same effect. 

All Uniface Applications  
---  
?|  Causes the command line dialog to be displayed.   
[/adm](adm.md)| Specify the directory where the application's configuration files are located   
[/asn](asn.md)|  Specify the assignment file used by the application.   
[/bat](bat.md)|  Start the application in batch mode.   
/dir|  Specify the working directory for a Uniface application.   
/dnp|  Register a client application or Uniface Server under a symbolic name with a Uniface Router.   
/ini|  Specify the initialization file or GUI resource file used by the application.   
/log|  Provide logon information to a database or network.   
/pri| Specify the types of messages sent to the message frame or log file.   
/tfi|  Play back the recorded keystrokes stored in a test file output file.   
/tfo|  Record keystrokes in a Uniface application running in character mode to an ASCII file .   
/ust|  Register a client application or Uniface Server under a symbolic name with a Uniface Router.   
/who|  Display the Uniface installation parameters.   
Compiler  
[/all](all.md)|  Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.   
[/app](app.md)|  Compile startup shells.   
[/ceo](ceo.md)|  Compile entity collection operations and occurrence operations.   
/con (and /anm)|  Analyze application models and create entity descriptors.   
/cpt| Compile all components, including forms, reports, server pages, services, entity services, and session services.   
/dev|  Compile device translation tables.   
/dsp|  Compile dynamic server pages.   
/dtd|  Compile DTD objects.   
/esv|  Compile Uniface entity service components.   
/ext| Copy the server page layout to an external file.   
/frm|  Compile Uniface form components.   
/gly|  Compile glyphs.   
/inf|  Display the information listing and warning and error messages when compiling.   
/lib|  Compile global Procs and variables in a library.   
/lis|  Produce compile listings of Proc modules for components, startup shells, menus, and global Proc.   
/men|  Compile menu bars, menus, and menu items.   
/mes|  Compile global messages, help texts, and language setups.   
/noc| Compile and save components to disk without compressing them.   
/obj|  Compile global objects.   
/pan|  Compile panels.   
/rpt|  Compile Uniface report components.   
/sig|  Compile component signatures.   
/ssv|  Compile Uniface session service components.   
/svc|  Compile Uniface service components.   
/sym| Specify whether object references are generated during compilation, and where they are located.   
/tra|  Compile keyboard translation tables.   
/usp|  Compile static server pages.   
/war|  Display warning and error messages when compiling.   
Deployment Utility  
[/abt](abt.md)| Display information about the deployment utility.   
/hlp| Display help information for the deployment utility.   
/sil| Perform silent deployment.   
/ual| Log deployment activity and error messages to ArchiveName.ual.   
/uar| Specify the Uniface deployment archive file name for the deployment utility.   
/ver| Display the Uniface version of the archive.   
Development Object Utilities  
[/cln](cln.md)|  Clean up components.   
/key|  Build keyboard translation tables in a character-based interface.   
/lse|  Copy language setups to a file.   
/tst|  Run a component or startup shell in test mode.   
/whr|  Copy selected occurrences   
Distribution  
/imp|  Import an application export file.   
/urr|  Create or re-create the USYS:uana.urr or USYS:udesc.urr files used for classic deployment.   
/var=|  Specify library for export.   
Integration  
/bare| Import a Document/Literal WSDL file using the Document/Literal Bare binding style.   
/dataonly| Create entities and models.   
/ent|  Specify entity name for import interface definitions to integrate call-out.   
/gen| Generate sample XML, which describes what is required for each complex parameter, or where possible, generate entities for complex data.   
/mwr| Specify the type of middleware used for call-out or call-in when importing or exporting of interface definitions.   
/nosig|  Checks syntax only. No signatures, entities, or occurrences are updated or added.   
/pth| Specify the path name for generation of Java files for Java call-in, or for stub-code generation for C call-in and C call-out..   
/rpcencoded| Create an RPC/Encoded WSDL file from a Uniface signature.   
/sti| Import interface definitions to integrate call-out to web services, various types of middleware, or to generate C call-in stub code for all types of components.   
/verbose|  Display parse tree and messages.   
Other Utilities  
/cpy| Copy data from one DBMS to another.   
/deb|  Specify Uniface Debugger options.   
/dis|  Create a set of application distribution files containing compiled application objects.   
/dol|  Create or re-create the USYS:uobj.dol file for classic deployment.   
/exe|  Run a form of the Uniface Development Environment.   
/ins| Install (or reinstall) the requested Uniface information from the installation kit.   
/pid| Specifies a type library to be loaded into Uniface.   
/plg| Puts messages in the specified log file.   
/rma|  Start the Deployment Environment, or compile the specified components if you have no license for the Development Environment.   
/sto|  Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.   
Uniface Router and Server  
/delacc|  Delete a Uniface Router or Uniface Server account on Windows platforms.   
/drv|  Specify the role of the Uniface Server.   
/ex| Instruct the Uniface Router to create an exclusive connection from the client to the Uniface Server.   
/gates| Specify a range of ports to be searched for starting an exclusive server over TCP.   
/hostrc| Specify that the host name should be used for reconnecting to an exclusive Uniface Server.   
/inst| Specify a unique service name by which the Uniface Router should be installed and registered on Microsoft Windows.   
/max|  Specify the maximum number of instances of a shared Uniface Server that the Uniface Router can start.   
/maxidle|  Specify the maximum idle period for a shared Uniface Server.   
/maxreq|  Specify the maximum number of requests a shared Uniface server can execute.   
/newacc| Create a new account on Windows platforms for the Uniface Router or Uniface Server.   
-nosu| Direct the Uniface Router to start the Uniface Server via the remote shell -rsh.   
/passwd| Creates a password for the newly created Uniface Server or Uniface Router account.   
/rem| Remove a Uniface Router installed as a service on Microsoft Windows.   
/show| Show the parameters used by an installed Uniface Router.   
/shr| Specify that the Uniface Router manages the connection between the client and the Uniface Server.   
/stop (and /shut)|  Stop a running Uniface Router.   
/su| Direct the Uniface Router to start the Uniface Server in the environment of the user   
/uec| Instruct the Uniface Router to check whether a connected client is still active, after a specified timeout interval.   
/vfy| Instruct the Uniface Router to have a blocked connection thread check whether the connection must be verified, after the specified interval.   
  
**Related Information**  

[Command Line Interface](commandLineInterface.md "Uniface provides a command line interface that enables you to access many functions without actually opening the user interface. By running a Uniface executable \(such as idf.exe or uniface\) with command line switches you can compile objects, debug applications, import and export, specify assignment files, and more.")