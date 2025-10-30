[📋 Table of Contents](../toc.md)

---

# Installing Uniface on Windows

## Before You Begin

Administrator rights are required to install Uniface.

![Note icon](../images/note_icon.gif)Note: Install Uniface into a clean directory. Do not install over a Uniface APS installation. 

  1. Run the main setup.exe program from the E-Distribution, as Administrator. (Right-click and choose Run as administrator).

![Tip icon](../images/tip_icon.jpg)Tip: If the path to the setup.exe program is long, consider mapping a drive to the location to make it shorter. The installation may fail if the complete path and file name of a file being copied exceeds 255 characters, either of the source file or the destination file.

  2. Choose Install Uniface and follow the prompts. 

The installation program itself includes on-screen information on the meaning and consequences of the choices you make. 

![Note icon](../images/note_icon.gif)Note: 

Among the information you are prompted for are the Windows user accounts under which to run the Uniface Server and Uniface Router. The default account names (and passwords) are userver and urouter. If you don't change these values, the installer will try to create these accounts. 

If these accounts are new, you will probably need to choose better passwords that comply with your system password policy. If the userver and urouter accounts already exist, specify their existing passwords.

If it is not possible to add these user accounts, specify an existing Windows account under which these services can run.

During installation, the Uniface Distributed License Management (Uniface DLM) is installed (if it is not already available), as well as Uniface.

  3. Restart your computer to ensure that all services, libraries, and settings are applied.

  4. After installing and restarting your machine, modify the permissions on the Uniface installation folder so that you can modify configuration files (in \common\adm and \uniface\adm), add files to the virtual web directory (\uniface\webapps), arite log files, and so on. 

  5. If required, install the licenses using Uniface DLM. 

![Note icon](../images/note_icon.gif)Note: You will need to run Uniface DLM as administrator. 

For details, refer to Configuring the License Environment on Windows in the Distributed License Management Licensing Guide, available as a PDF on the distribution medium.

After installation, Uniface is installed and configured according to the settings you selected. For example, if you chose the default settings for the development suite:

  * Uniface is installed in the specified directory, By default, this is C:\Program Files(86)\Uniface\Uniface Version.

  * The Repository is located in the specified user data directory. By default, this is C:\Users\UserAccount\Documents\Uniface Version Development\project\dbms.

![Note icon](../images/note_icon.gif)Note: By default, Uniface defines the user data directory under your user account. The directory Uniface Version Development is visible under My Documents in the Documents Library.

  * The Uniface Router and Tomcat Web Server are automatically started as services with the specified port ranges.

## What to Do Next

If you want to change the configuration, for example, to use a different database or another web server, refer to the configuration documentation in the Uniface Library. 

**Subtopics**

  * Silently Installing Uniface on Windows  
It is possible to install Uniface products without user interaction by running setup.exe from the command line with command line parameters. This can be useful when you are deploying Uniface applications to multiple users.

**Related Information**  

Uniface Installer for Windows

Silently Installing Uniface on Windows

Upgrading From a Previous Release of Uniface 9