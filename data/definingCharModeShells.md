[📋 Table of Contents](../toc.md)

---

# Define a Character Mode Application Shell

Create a startup shell for Uniface applications that run in character mode on any supported platform, such as Unix, Linux, or VMS.

At a minimum, the startup shell should activate the default form for the application.

  1. Choose Editors ► Startup Shell and enter a name for the new shell. 

The shell editor (Define Startup Shell Properties) is displayed.

  2. In the Shell Type property, choose Character mode.

The editor display a tab for More properties, in which you can define your own properties. 

  3. Set the properties applicable for your application.

     1. If you have defined global objects such messages and menus, click >> beside Library and select the application library containing these objects.

     2. Similarly, select the initial application menus and panels. (These may be overridden by form menus and panels.)

  4. Click Triggers to display the Trigger Editor.

  5. Write Proc code in the Application Execute to define the application environment, default form, and other behavior required to initialize the application. 

For example, you can set the language and library, or open a database that requires explicit logon information. 

For more information, see [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.").

  6. Optionally, write code in other triggers to respond to user events and messages from other components.

     * [Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")
     * Menu (Application)
     * Pulldown (Application)
     * Switch Keyboard
     * User Key (Application)
  7. Define the layout of the startup shell. Choose Go To ► Paint Tableau. 

![Note icon](../images/note_icon.gif)Note: This is not a graphical editor, in that the frames are not reflected on the tableau. Instead, it lists individual frame areas which have properties that define the dimensions and characteristics. Uniface automatically specifies the MESSAGE and FORMAREA frames.

     1. To edit an existing frame definition, position the cursor on the name and press `[Ctrl]`, `[F]` (^FRAME) to display the Edit Frame dialog. Edit the definitions and click Save.

     2. To define a new frame, position the cursor on a definition (or at the end the existing frames for a new definition) and press GOLD, F (usually `[Ctrl]`, `[F]`) to display the frame properties.

If you have defined dropdown or popup menus, you can define the PULLDOWN and MENU frames to determine their dimensions.

     3. Set the frame properties. For information on valid values, press F1.

     4. To control the position of the MESSAGE frame and the PULLDOWN frame, you can set the $MESSAGE_LINE and $MENU_BAR assignment settings. For more information, see $MESSAGE_LINE and $MENU_BAR.

  8. Define the types of I/O messages that should be sent to the message frame. Go To ► I/O Messages

I/O messages provide useful debugging information, particularly when you experience performance problems. 

  9. Compile the startup shell. Choose File ► Compile.. 

**Related Information**  

[Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")