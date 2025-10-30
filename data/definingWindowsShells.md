[📋 Table of Contents](../toc.md)

---

# Define a Windows Application Shell

Create a Windows startup shell for Uniface applications that run on any supported Windows platform.

At a minimum, the startup shell should activate the default form for the application.

  1. Choose Editors ► Startup Shell and enter a name for the new shell. 

The shell editor (Define Startup Shell Properties) is displayed.

  2. In the Shell Type property, choose Windows.

The editor displays tabs for Image, Other, and More properties. 

  3. Set the properties applicable for your application.

![Note icon](../images/note_icon.gif)Note: You can define your own properties in the More tab. 

     1. Enter Title Bar Text to be displayed in the title bar instead of the application name. For example My Application instead of MYAPP.

     2. If you have defined global objects such messages and menus, click >> beside Library and select the application library containing these objects.

     3. Similarly, select the initial application menus and panels. (These may be overridden by form menus and panels.)

     4. To define a background image for your application window, set the properties in the Image tab. 

     5. To set Window properties, such as the buttons displayed in the title bar, set properties in the Other tab. 

![Tip icon](../images/tip_icon.jpg)Tip: If you define the Title Bar Text ensure the Caption is enabled. Otherwise the text will not be displayed.

  4. Click Triggers to display the Trigger Editor. 

  5. Write Proc code in the Application Execute to define the application environment, default form, and other behavior required to initialize the application. 

For example, you can set the language and library, or open a database that requires explicit logon information. 

For more information, see [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.").

  6. Optionally, write code in other triggers to respond to user events and messages from other components.

     * [Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")
     * Menu (Application)
     * Switch Keyboard
     * User Key (Application)
  7. Compile the startup shell. Choose File ► Compile.. 

**Related Information**  

[Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")