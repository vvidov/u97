[📋 Table of Contents](../toc.md)

---

# Installing Uniface on Windows CE Devices

You can install Uniface on your Windows Mobile device by using the PC-based installer or by copying the CAB file to the device and tapping it.

## Before You Begin

To use the PC-based installer, the Windows Mobile Device Center 6 or higher must be installed.

  1. To install Uniface using the PC-based installer:

     1. Ensure that the device is cradled.

     2. Start the installer Ce2_Setup. 

The standard CE Application Manager dialog is displayed. If you have your device attached, the installer automatically installs Uniface onto the device, and then prompts you to check your device for further instructions.

     3. On the PC, press OK and then Finish.

     4. On the device, choose Yes to soft reset it. 

  2. To install Uniface from the CAB file:

     1. Move the CAB file Uniface.ce2.CAB onto your device, in one of the following ways:

        * Copy it onto a memory card and insert it into your device. 

        * If you are connected to a LAN, use File Explorer to copy it from a remote host onto your device. 

        * Use infrared or Bluetooth to beam the CAB file from one device to another. 

     2. On the mobile device, start File Explorer, navigate to the directory where the CAB file is located, and tap the CAB file once to start installation. 

     3. When asked to soft reset choose Yes. 

If you have ActiveSynch or Windows Mobile Device Center, an entry for Uniface Nine is added in  Add/Remove Programs. However, if you go to  Add/Remove Programs in the Control Panel, there is no entry for Uniface Nine Mobile. 

## What to Do Next

![Note icon](../images/note_icon.gif)Note: The preceding installation procedures also apply when you create a CAB file and installer for your own application.

Uninstalling and Reinstalling Uniface on Mobile Devices

[Installing Uniface Licenses on Windows CE Devices](installingLicenses.md "The appropriate Uniface Licenses must be installed on the mobile device or emulator before you can run Uniface. This is handled by the Distributed License Management \(DLM\). For details on installing and using DLM, consult the DLM documentation.")

[Creating and Deploying CAB Files](creatingCABFiles.md "Most mobile applications are installed from CAB files. You can also deploy Uniface applications in this way. The CAB file can contain not only your mobile application components, but the Uniface installation.")