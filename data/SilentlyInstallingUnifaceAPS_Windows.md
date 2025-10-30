[📋 Table of Contents](../toc.md)

---

# Silently Installing Uniface on Windows

It is possible to install Uniface products without user interaction by running setup.exe from the command line with command line parameters. This can be useful when you are deploying Uniface applications to multiple users.

Syntax: Path setup.exe -r | -s -f1InstallParamsFile

  * Pathcomplete path to the Uniface setup.exe program on the distribution medium. For example, if you have mapped the E: drive to the location of your unzipped Uniface installation files, it would be `E:\uniface_setup\win\`

  * -r record the installation parameters in a specified file

  * -s silently install the product using the specified parameter file

  * -f1InstallParamsFilecomplete path and file name to which the installation data is written during the recording, or from which it is read during the silent installation. 

![Caution icon](../images/caution_icon.jpg)Caution:

Although the setup parameters file can be edited, this requires knowledge of the format and is not recommended. 

  1. Create an installation parameters file. Run the uniface_setup\win\setup.exe program from the command line, with the -r (record) options.

For example, if E is a network drive letter where the Uniface distribution medium is available: 
         
         E:\uniface_setup\win\setup.exe -r -f1D:\setup.iss 

As you follow the prompts of the setup program, these options create a file called setup.iss.

  2. To silently install the product on another machine, run the setup program with the -s (silent) options.

For example, to install using the previously-created setup.iss file:
         
         E:\uniface_setup\win\setup.exe -s -f1D:\setup.iss 

**Related Information**  

Uniface Installer for Windows

[Installing Uniface on Windows](InstallingUnifaceAPS_Windows.md)