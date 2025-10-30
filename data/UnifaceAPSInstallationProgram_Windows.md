[📋 Table of Contents](../toc.md)

---

# Uniface Installer for Windows

The Uniface installer prompts you for the information it needs, and provides on-screen guidance to help you make the appropriate choices.

The information you are asked to provide includes:

Requested Information  |  Description   
---|---  
Installation Folder |  File system location where Uniface should be installed.  ![Note icon](../images/note_icon.gif)Note: It is not possible to install over an existing installation.   
Suite |  Choose whether to install the Development  suite or the Deployment suite. If you install the Development suite, all products are automatically installed. If you install the Deployment suite, you can choose the products and tools that you want to install.  
Features |  If you chose the Deployment suite, select the products you want to install  
Program Folder |  Name of the program folder in the Windows Start menu.  
User Data |  Location for the default SQLite databases created for the Uniface Repository and user data.  
Java Runtime Environment (JRE) Configuration |  Choose whether to use the JRE provided by Uniface or an existing JRE installation.  
Character Set |  Choose the character set or code page appropriate for your language.   
Service names and port numbers |  Specify the names and port number to be used for the Uniface Router and Tomcat services. During installation, these server processes are installed as Windows services.  The installer checks whether the default port numbers are already in use and suggests the next available port numbers.   
  
It is possible to install Uniface without user interaction by running setup.exe with command line parameters. This can be useful when you are deploying Uniface applications to multiple users. 

**Related Information**  

[Installing Uniface on Windows](InstallingUnifaceAPS_Windows.md)

[Silently Installing Uniface on Windows](SilentlyInstallingUnifaceAPS_Windows.md "It is possible to install Uniface products without user interaction by running setup.exe from the command line with command line parameters. This can be useful when you are deploying Uniface applications to multiple users.")