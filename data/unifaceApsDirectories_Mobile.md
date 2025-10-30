[📋 Table of Contents](../toc.md)

---

# Uniface Mobile Directory Structure

On Windows Mobile devices, Uniface installs its deployment environment, which includes the Uniface runtime engine, Uniface Settings control panel, and configuration files. Sample configuration files for deploying your own Uniface mobile applications are also included.

Uniface is installed in \Program Files\Uniface Nine or \Storage Card\Uniface Nine, where Program Files and Storage Card are replaced by the equivalent name for the language of the device. For example, on Dutch devices they would be Programmabestanden and Opslagkaart, respectively.

The Uniface installation directory contains the following directory structure and files:

  * \commonincludes common components, executable and binary files, configuration files

    * \admholds the dbms_deployment.asn and usys.asn assignment files

    * \binexecutables and DLLs

    * \loglog files (empty at first)

    * \projectlocation for user application components and startup shells

    * \project\dbms\deploymentlocation of sequential and EDB database files, as specified in sample.asn

    * \usyslocation for shared 4GL components, including the user application's uobj.dol and udesc.urr (classic deployment) 

  * \uniface\admcontains the sample.asn and usys.asn assignment files, which need to be modified and renamed to suit a user-deployed application.

  * \usettingcontains everything needed by the Uniface Setup control panel. The contents of this directory and its subdirectories should not be modified.

    * \admcontains the usetting.asn assignment file. 

    * \usyscomponents of the Uniface Setup control panel.

The Uniface Setup control panel also uses usys.dol and usys.urr from \common\usys, so these files should never be removed or replaced. The actual control panel is the file usetting.cpl, which is installed in \Windows. 

**Related Information**  

[Installing Uniface on Windows CE Devices](installingUnifaceOnMobileDevices.md "You can install Uniface on your Windows Mobile device by using the PC-based installer or by copying the CAB file to the device and tapping it.")

[Deploying Windows CE Applications](deployingMobileApps.md "You can deploy a Uniface mobile application using the standardized approach or the classic approach. With either approach, you can also create a CAB file, which can be installed on the device using ActiveSync.")