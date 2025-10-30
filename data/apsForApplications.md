[📋 Table of Contents](../toc.md)

---

# Startup Shells for Client/Server Applications

An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.

The startup shell runs the form components, and the menus, toolbars, and panels that may be associated with the application and its forms. It invokes the Proc code in the Application Execute trigger and displays the initial form and a message line in which application messages are displayed.

Startup shell triggers can be used to define behavior for setting up the application environment, authenticating users, executing components, and cleanup operations. A startup shell can also have an associated library containing messages, global Proc, and other applicable global objects, such as menus. 

Uniface has two types of application startup shell:

  * Windowsfor Windows applications, a number of properties can be set that control the appearance of the application window, such as background color or image, title bar text, and so on. For more information, see Define a Windows Application Shell.

  * Character Modefor character-based applications, the shell enables you to define the layout and behavior. The appearance is determined by text colors and video attributes, which can be set in configuration files. For more information, see Define a Character Mode Application Shell.

##  Properties of Startup Shells for Applications

  * Title Bar Text
  * Library
  * Menu Bar
  * Pop-Up Menu
  * Panel
  * Session Panel
  * Panel Position

You can define additional properties for the background image, title bar, and other windows behavior for Windows-based applications. For more information, see Properties of Windows Application Shells.

**Subtopics**

  * Properties of Windows Application Shells  
For Windows applications, you can define a background image, title bar, and other properties of the application window.
  * Define a Windows Application Shell  
Create a Windows startup shell for Uniface applications that run on any supported Windows platform.
  * Define a Character Mode Application Shell  
Create a startup shell for Uniface applications that run in character mode on any supported platform, such as Unix, Linux, or VMS.

**Related Information**  

Developing Desktop Applications

Define a Windows Application Shell

Define a Character Mode Application Shell