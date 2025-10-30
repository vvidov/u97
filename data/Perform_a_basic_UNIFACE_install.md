[📋 Table of Contents](../toc.md)

---

# Installing Uniface on Unix and Linux

The Uniface installation program and related files are provided in a self-extracting zip file. After extracting the file you can run the Uniface installer.

## Before You Begin

Ensure that you:

  * Download and extract the self-extracting zip file containing the Uniface installation program and Distributed License Manager (DLM) 4.5.

  * Install the Distributed License Manager (DLM) 4.5. 

For platform requirements, zip file names, and extraction instructions, refer to the readme.htm file.

The Uniface installer displays a number of screens to guide you through the rest of the installation process for Uniface. In any screen, you can press F3 to exit the installation process. On most of the other screens, you can press F12 to return to the previous screen.

Steps

  1. Run the installer install.sh for your platform:

/uniface/ Platform/install.sh, where Platform is a three-letter mnemonic for your platform (for example, hp9, rs6, or sl7).

  2. Specify the directory where you want to install Uniface.

  3. Select the deployment products you want to install. 

A plus sign to the right of the product component (or subcomponent) indicates that there are subcomponents. Press F2 to see them; press F1 for a description of each component.

By default all client and server components are installed, but you can select the individual components. 

  4. Specify the directory where DLM is installed.

  5. Specify the port number for the Uniface Router. By default, Uniface uses 13001 or the next available number.

  6. Provide the first port number to use for the Apache Tomcat Web server. By default this is 8080, or the first available port number after this, for example 8084.

  7. Select the character set (code page) appropriate for your language from the list of languages.

  8. Confirm your previous selections, including the installation folder you specified and the product components you selected. 

Press Enter to continue or F12 to go back to previous screens.

The installation program creates and copies the required directories and files, and creates default assignment files. As it runs, the installer displays progress messages on the screen and also writes messages to the file install.err.

![Note icon](../images/note_icon.gif)Note: The install.err file is a log file that contains progress messages, as well as error messages (if any).

You should see the word Done after each of the installers progress steps, indicating that it has been successfully completed. If there was a problem at any stage, look in the install.err file for details.