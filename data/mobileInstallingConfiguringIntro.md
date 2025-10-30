[📋 Table of Contents](../toc.md)

---

# Installing and Configuring Uniface on Windows CE

Uniface for Windows Mobile is delivered as a CAB file that can be copied or installed onto a mobile device.

SmartPhones and Pocket PC's come with ActiveSync, a synchronization program developed by Microsoft. Normally, software in the form of CAB files is installed with an installer that runs on Windows and which uses ActiveSync to actually install it on the device. The Application Manager component of ActiveSync can be used to install and uninstall applications. 

**Subtopics**

  * Uniface Mobile Directory Structure  
On Windows Mobile devices, Uniface installs its deployment environment, which includes the Uniface runtime engine, Uniface Settings control panel, and configuration files. Sample configuration files for deploying your own Uniface mobile applications are also included.
  * [Installing Uniface on Windows CE Devices](installingUnifaceOnMobileDevices.md)  
You can install Uniface on your Windows Mobile device by using the PC-based installer or by copying the CAB file to the device and tapping it.
  * [Installing Uniface Licenses on Windows CE Devices](installingLicenses.md)  
The appropriate Uniface Licenses must be installed on the mobile device or emulator before you can run Uniface. This is handled by the Distributed License Management (DLM). For details on installing and using DLM, consult the DLM documentation.
  * Uninstalling and Reinstalling Uniface on Mobile Devices  
As a result of the limited memory and space on mobile devices, you may need to uninstall and reinstall Uniface from time to time.
  * [Configuring Windows CE Applications](configuringMobileApplications.md)  
To configure mobile applications you need to set assignment and initialization settings.
  * [Assigning Actions to Hot Keys on Windows CE Devices](configuringHotKeysOnMobileDevices.md)  
Using the Uniface Setup utility, users can assign application actions to mobile device keys. 

**Related Information**  

Developing for Windows CE

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")