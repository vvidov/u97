[📋 Table of Contents](../toc.md)

---

# Define a Startup Shell 

A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.

To define a startup shell:

  1. Choose Editors ► Startup Shell and enter a name for the new shell. 

The shell editor (Define Startup Shell Properties) is displayed.

  2. In the Shell Type property, choose the type of startup shell you are defining.

The editor now displays the properties available for that component.

  3. Set the properties applicable for your startup shell.

The left side of the editor allows you to define the library and global objects that the application requires, if any. The tabs to the right enable you to define properties that are specific to the type of shell.

  4. For an application shell or server shell, click Triggers to display the trigger editor. 

  5. Write Proc code in the applicable triggers to define the application environment, default form, and other behavior required to initialize the application. 

For example, use the Application Execute trigger to set the language and library, or open a database that requires explicit logon information. 

  6. Compile the shell. Choose File ► Compile. 

**Related Information**  

Startup Shells

Define a Windows Application Shell

[Define a Character Mode Application Shell](definingCharModeShells.md "Create a startup shell for Uniface applications that run in character mode on any supported platform, such as Unix, Linux, or VMS.")

[Define an Application Server Shell](definingServerShells.md "Create a an application server shell when you want to define customized behavior for a Uniface server.")

[Define a Mobile App Shell](definingMobileShells.md "You need to create a mobile app shell to build your app using the Buildozer build service.")