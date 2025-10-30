[📋 Table of Contents](../toc.md)

---

# Installing Uniface on OpenVMS

The Uniface installation program and related files are provided in a self-extracting zip file. After extracting the file you can run the Uniface installer.

## Before You Begin

Before installing Uniface, ensure that you:

  * Download and extract the self-extracting zip file containing the Uniface installation program and Distributed License Manager (DLM) 4.5.

  * Install the Distributed License Manager (DLM). 

For platform requirements, zip file names, and extraction instructions, refer to the readme.htm file.

The installer displays a number of screens to guide you through the rest of the installation process for Uniface. In any screen, you can press F3 or F9 to exit the installation process. On most of the other screens, you can press F4 or F12 to back up to the previous screen.

  1. Run the installer command file install.com  

  2. In the Welcome screen, press Enter to continue.

  3. On the next screen, specify the directory where you want to install Uniface, then press Enter to continue.

  4. Select the deployment products you want to install, one product at a time. Press F1 or F7 for a description of the product; press F2 or F8 to see the subcomponents, if any.

  5. Specify the directory where DLM is installed.

  6. Specify the port number for the Uniface Router. By default, Uniface uses 13001 or the next available number. 

  7. Select the character set (code page) appropriate for your language from the list of languages.

  8. Review your previous selections. Press Enter to continue or F4 or F12 to go back to previous screens.

The installation program creates and copies the required directories and files, and creates default assignment files. As it runs, the installer displays progress messages on the screen and also writes messages to the file install.err.

![Note icon](../images/note_icon.gif)Note: The install.err file is a log file that contains progress messages, as well as error messages (if any).

You should see the word Done after each of the installers progress steps, indicating that it has been successfully completed. If there was a problem at any stage, look in the install.err file for details.

## What to Do Next

Modify the login.com login script of all users that will be running a Uniface Server so that it can be run without error in batch mode (that is, non-interactively). 

If web functionality is required (for web applications or web services), you must configure a web server.