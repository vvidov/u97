[📋 Table of Contents](../toc.md)

---

# Startup Shell Paint Tableau

Define the layout of an application screen for use in character mode. 

The screens in a character mode application typically contain form and a message line. They may also contain a menu bar or popup menu. In the startup shell, these are treated as fields for which you can define frame properties which determine the layout and appearance.

This editor lists individual frame areas, which have properties that define the dimensions and characteristics.These definitions are compiled into a shell.aps file. It is not a graphical editor, in that the frames are not reflected on the tableau. 

Uniface automatically includes the MESSAGE and FORMAREA frames. 

![Note icon](../images/note_icon.gif)Note:  The definitions specified here are ignored in GUI environments. 

## Frames

The following frames can be defined:

  * MESSAGEdisplays Uniface messages; default width is 80 characters

  * FORMAREAdisplays forms; default width is 80 characters

  * PULLDOWNdisplays a menu bar

  * MENUdisplays a pop-up menu

  * DATEdisplays the date when the application was started

  * TIMEdisplays the time when the application was started

## How to

[Define a Startup Shell](definingStartupShells.md "A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.")

**Related Information**  

[Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.")