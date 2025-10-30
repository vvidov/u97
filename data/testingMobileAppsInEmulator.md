[📋 Table of Contents](../toc.md)

---

# Running Applications on the Windows CE Device Emulator

Running a Uniface Mobile application on an emulator requires you to deploy your application similar to the way you would on a real device. You can deploy the application using the standardized deployment approach or the classic approach.

## Before You Begin

For Windows Mobile 5.0, you can test using the Windows CE Emulator. This is supplied with Microsoft Visual Studio, or you can download a standalone emulator. 

If you use the standalone emulator, first download and install Standalone Device Emulator 1.0 with Windows Mobile OS Images, then download and install Microsoft Device Emulator 2.0 Standalone Release. You will also need to download and install the Virtual PC 2007.

You must have Microsoft ActiveSync or Windows Mobile Device Center is installed on your machine.

To test using the Windows CE Device Emulator:

  1. Install the emulator and configure it to use a local directory as an emulated storage device.

     1. On your local system, create a directory to be used as an emulated storage device. for example, D:\mobile.

     2. Install the emulator according to the installation instructions.

First install the emulator itself (V1Emulator.zip), then the Virtual PC 2007, and finally the OS images (efp.msi). 

     3. Start the Device Emulator and choose File ► Configure.

     4. In the General tab, specify the directory (D:\mobile) in the Shared folder  field.

  2. Configure the synchronization software to recognize the emulator.

For example, for ActiveSync, choose File ► Connection Settings, and select Allow connections to one of the following:. Choose DMA.

  3. Install Uniface on the Device Emulator.

     1. Choose Install Uniface Mobile from the distribution media.

The Uniface.ce2.CAB is copied to the Uniface Nine Mobile (ce2) directory of your synchronization software, for example: C:\Program Files\Microsoft ActiveSync\Uniface Nine Mobile (ce2).

     2. Start the Device Emulator Manager,, select the device, right-click and choose Cradle from the context menu.

![Device Emulator Manager: Cradle action](../images/DeviceEmulatorManager_Cradle.png)

The synchronization software should automatically transfer Uniface to the device. If it does not, choose Tools Add/Remove Programs, select Uniface Mobile and clikc OK.

     3. When prompted, choose to install to the Storage card.

![Tip icon](../images/tip_icon.jpg)Tip: Installing Uniface to a storage card makes it easier to copy required files to the Uniface installation for testing. However, it should not be used when installing Uniface on an actual device because storage cards are not always reliable. 

     4. When prompted to reset the device, click No.

![Caution icon](../images/caution_icon.jpg)Caution:

If you click Yes, the Device Emulator does a hard reset, and you will have to install Uniface again.

     5. From the Device Emulator menu, choose File ► Reset ► Soft.

After installation, Uniface is installed in StorageCard\Program Files\Uniface Nine and and a Uniface icon is added to Programs on the Device Emulator. 

![Graphical content.](../images/UnifaceInstalledOnEmulator.png)

  4. Install the Uniface licenses on the emulator. For more information, see [Installing Uniface Licenses on Windows CE Devices](installingLicenses.md "The appropriate Uniface Licenses must be installed on the mobile device or emulator before you can run Uniface. This is handled by the Distributed License Management \(DLM\). For details on installing and using DLM, consult the DLM documentation.").

  5. Deploy the application. 

     1. Copy the application files (and data) to Uniface project directory in the shared directory (for example, D:\mobile\Program Files\Uniface Nine\common\project).

     2. Reconfigure the emulated storage device, by clearing, then resetting the Shared folder .

(Choose File ► Configure, clear the Shared folder  field, and click OK. Repeat, this time entering the directory name again.

This is equivalent to removing and inserting the storage device.

For more information, see [Deploying Windows CE Applications](deployingMobileApps.md "You can deploy a Uniface mobile application using the standardized approach or the classic approach. With either approach, you can also create a CAB file, which can be installed on the device using ActiveSync.").

  6. If you do not have the DBE, ORL , or EDB databases installed, you can use the SEQ connector to write sequential files for testing purposes. 

The SEQ connector may encounter problems when writing many files on the emulated storage card of the emulator. Therefore, consider using the [ENTITIES] section of the assignment file to redirect these files to the native file system, rather than to the emulated Storage Card. For example: 
         
         [DRIVER_SETTINGS]
         SEQ      U1.0
         
         [PATHS]
         $SEQ    SEQ:||
         $DEF   $SEQ
         
         $SYS   $DEF
         $UUU   $DEF
         $WFM   $DEF
         
         [ENTITIES]
         ORDER  \temp\ORDER.UDF
         ITEM   \temp\ITEM.UDF

  7. To start your application: 

     1. Tap Start ► Programs ► Uniface. 

     1. In the command line dialog, enter the command line arguments required by your application and press OK. 

At a minimum, this is the startup shell name.