[📋 Table of Contents](../toc.md)

---

# Define Startup Shell Properties

Use this editor to define the properties and triggers (if applicable) of a startup shell.

The properties that you can set depend on the type of startup shell, as selected in Shell Type. If there are many properties specific to a type, they are displayed in different tabs. 

![Tip icon](../images/tip_icon.jpg)Tip: The Syntax hint provides information on the syntax or other information for the selected property.

Use the More tab to define your own properties. 

Properties typically have both a logical names used for display and a technical name, which may be used to address the property in Proc (using $applproperties) or configuration files (usys.ini). You can display this technical name by selecting Show technical names.

## How to

  * [Define a Windows Application Shell](definingWindowsShells.md "Create a Windows startup shell for Uniface applications that run on any supported Windows platform.")
  * [Define a Character Mode Application Shell](definingCharModeShells.md "Create a startup shell for Uniface applications that run in character mode on any supported platform, such as Unix, Linux, or VMS.")
  * [Define an Application Server Shell](definingServerShells.md "Create a an application server shell when you want to define customized behavior for a Uniface server.")
  * [Define a Mobile App Shell](definingMobileShells.md "You need to create a mobile app shell to build your app using the Buildozer build service.")

## Common Properties

  * [Shell Type](ShellType.md "Determines the type of application that the startup shell executes. One of windows, character mode, mobile, or server. The type of shell determines the properties and triggers that you can define.")
  * [Description](Description_UDESCR.md "Brief description of the development object.")
  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

## Properties and Triggers

The type of startup shell determines the properties and triggers that you can define in the shell. For more information, see [Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.").

Windows and Character Mode

Properties |  Triggers  
---|---  
[Title Bar Text](TitleBarText.md "Title displayed in the title bar of the window for a Windows startup shell.") (Windows only)  
[Library](LIBRAR_Library.md "Specifies the library containing the global objects used by the component or startup shell. If no library is specified, the library defined for the application startup shell is used. Otherwise, SYSTEM_LIBRARY is used as the default.")  
[Menu Bar](UPULL_MenuBar.md "Name of the menu bar initially displayed for the current form or application shell.")  
[Pop-Up Menu](UPOPUPMENU_popupMenu.md "Context-sensitive menu that is displayed when the user clicks the Mouse button on the object associated with the menu.")  
[Panel](UPANEL_Panel.md "This property specifies the name of the panel that is displayed with the form or application shell at runtime.")  
[Session Panel](SPANEL.md "Specifies a panel that is available for the duration of the application session, even if a panel has been specified for the current component, or a toolbar definition exists.")  
[Panel Position](POSPANEL_PanelPosition.md "Position of the form or application shell panel when displayed at run time.") |  [Menu (Application)](Menu.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")  
[Pulldown (Application)](Pulldown.md "Location for handling the processing that should occur after the structure editor function ^PULLDOWN is activated.")  
[Switch Keyboard](SwitchKeyboard.md "Trigger for handling the processing for loading a new keyboard translation table.")  
[User Key (Application)](UserKey.md "Application-level trigger for handling the processing that should occur after a user-defined key is activated.")  
  
For Windows applications, you can set addition properties to control the appearance of a background image (optional) and application window in the Image and Other tabs. For more information, see [Properties of Windows Application Shells](apsForWindowsProperties.md "For Windows applications, you can define a background image, title bar, and other properties of the application window.").

For character-based applications, you can define the layout of the startup shell. Choose Go To ► Paint Tableau. 

Server

Properties |  Triggers  
---|---  
[Library](LIBRAR_Library.md "Specifies the library containing the global objects used by the component or startup shell. If no library is specified, the library defined for the application startup shell is used. Otherwise, SYSTEM_LIBRARY is used as the default.") |  [Application Execute](ApplicationExecute.md "Trigger that is executed when loading a startup shell for any Uniface application or application server; use for launching the environment and controlling the interaction of the application with the component manager.")  
[Asynchronous Interrupt (Application)](AsynchronousInterrupt.md "Location for handling asynchronous interrupts that come from outside the application, such as messages from other components.")  
[Pre Request](Pre_Request.md "Trigger for handling generic processing that must be performed before activating a component operation in a web environment.")  
[Post Request](Post_Request.md "Location for handling any global post processing.")  
  
For more information, see [Startup Shells for Application Servers](apsForServers.md "A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services.").

Mobile

For more information, see [Startup Shells for Mobile Apps](appShellForMobile.md "When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets.").

After defining properties, you can click Build App to login to Buildozer, submit the app to the build service, and logoff.

**Related Information**  

[Executing Applications](Run_your_applications.md "You can execute the application using uniface.exe or make a copy of uniface.exe with your application name.")