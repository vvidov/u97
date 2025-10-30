[📋 Table of Contents](../toc.md)

---

# Starting the Uniface Debugger

You can start a debugging session with the Uniface Debugger in several ways.

  * To start the Debugger from the Uniface program group, choose Client Debugger to debug a local client/server application, or Server Debugger to debug a Uniface Server application (including remote services and web application components).

  * To debug one component at a time in test mode, in the Component Editor, click the Test with Debug icon.  ![Graphical content.](../images/testDebug.gif)

Alternatively:

    1. In the Component Editor, choose File ► Editor Setup. Or you can choose Utilities ► Preferences ► Test mode.

    2. Select the Start Debugger on Start up.

    3. Compile the component, then choose File ► Test to test your compiled component. 

The Debugger starts automatically and takes control of execution.

  * For local applications, you can start the Debugger in Proc. Enter the debug statement in an appropriate location, depending on your needs.

The debug Proc statement has no effect when encountered inside a Uniface Server process.

![Caution icon](../images/caution_icon.jpg)Caution:

Ensure that you remove any debug statements before deploying the application in a production environment.

Table 1. Locations for debug Proc Statement Component |  Location |  Effect  
---|---|---  
Startup shell |  First line of Application Execute trigger |  Debugger starts as soon as the application begins and takes control of execution.  
Startup shell |  First line of Switch Keyboard trigger  |  Start the application and enter GOLD+Y to start the Debugger  
Startup shell |  First line of Menu trigger |  Start the application and enter GOLD+C to start the Debugger  
Any component |  Any trigger or Proc module |  Debugger starts whenever debug is reached.  
  
  * To start an application or component in debug mode, start the application using the [/deb](deb.md "Specify Uniface Debugger options.") command line switch in either the applications shortcut target or on the applications command line prompt.

You can optionally specify the name of the component you want to debug.

Both the Debugger and the application start automatically. The application stops on the first Proc statement and the Debugger takes control of Proc execution. 

**Related Information**  

[Execution Control](Execution_control.md "Debugger execution control commands allow the application to run through irrelevant parts of the Proc code \(under varying degrees of control\), and afterwards return control to the Debugger.")

[Remote Debugging over TCP](Debugging_an_application_remotely_using_the_Debugger.md "You can debug any Uniface application \(both client and server\) with a remote Uniface Debugger, where the Debugger runs on one machine and the application on another, communicating with each other over TCP.")

[Debugging a Web Application Over TCP](DebuggingWebApplicationOverTCP.md "You can debug a web application over TCP either remotely or locally. To do so, you need to start both the Uniface Server and the Uniface Debugger with the /deb command line switch specifying a common port number for the Uniface Debugger.")