[📋 Table of Contents](../toc.md)

---

# Creating and Deploying CAB Files

Most mobile applications are installed from CAB files. You can also deploy Uniface applications in this way. The CAB file can contain not only your mobile application components, but the Uniface installation.

## Before You Begin

To create a CAB file, you need CabWiz.exe, which is delivered with several products, including Microsoft Visual Studio, Embedded Visual C++ 4.0 , and InstallShield 7.0 and up. CabWiz.exe uses a configuration file with an .inf extension to assemble the contents of the CAB file. For details on using CabWiz.exe and .inf files, see the MSDN Web site ([msdn2.microsoft.com/en-us/library/default.aspx](msdn2.microsoft.com/en-us/library/default.aspx)).

  1. Create the CAB file:

     1. Create an .inf file that specifies the application properties, source files and locations, target file locations, registry settings, and shortcuts. 

For more information on the files and required for mobile deployment, see Application Resources for Windows CE Deployment.

     2. Run the CabWiz program to create the CAB file.

  2. If you want to enable the CAB file to be installed and uninstalled with ActiveSynch, create an installer.

The installer runs on the PC and uses ActiveSync to install the CAB file on the device. 

     1. Create an .ini file for the installer.

For example, create MyApp.ini with the following contents:
            
            [CEAppManager]
            Version      = 1.0
            Component    = MyApp
            
            [MYAPP]
            Description  = My Uniface Application
            Uninstall    = MyApp
            CabFiles     = MyApp.CAB

     2. Create a script that invokes ActiveSync to install the CAB file onto your device.

For example, create MyApp.bat with the following contents:
            
            @echo off
            
            REM The following assumes ActiveSync is installed in the default location:
            "%ProgramFiles%\Microsoft ActiveSync\CEAPPMGR.EXE" ".\MyApp.ini"

  3. Deploy the file on a mobile device. You can:

     * Copy the CAB file to the mobile device and tap it to install.

     * If you have ActiveSync installed, run the .bat script.

**Related Information**  

Installing Uniface on Windows CE Devices