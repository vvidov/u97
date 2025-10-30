[📋 Table of Contents](../toc.md)

---

# Deploying Windows CE Applications

You can deploy a Uniface mobile application using the standardized approach or the classic approach. With either approach, you can also create a CAB file, which can be installed on the device using ActiveSync.

## Before You Begin

  * Uniface must be installed on the mobile device before you can deploy your own mobile application. For more information, see Installing Uniface on Windows CE Devices.

  * Ensure that both the mobile device and the server where the Uniface Router is located have the appropriate DLM licenses installed. For more information, see Installing Uniface Licenses on Windows CE Devices. For more information on installing licenses for mobile, consult the DLM documentation.

  1. For standardized deployment:

     1. Create a Uniface archive file containing all the resources required by the application. For more information, see Deploy Using the Standardized Approach.

     2. Copy the .uar file, or the startup shell and component files into the UnifaceMobileDir\common\project.

  2. For classic deployment:

     1. Create or update the udesc.urr and the uobj.dol files using /urr and /dol command line switches. For more information, see [Deploy Using the Classic Approach](ClassicDeployment.md).

     2. To reduce the size of the DOL file, delete all files with the .gly extension that are not required by your application from the uobj.dol file. You can use the Resource Manager or another zip utility.

     3. Copy the startup shell and component files into the UnifaceMobileDir\common\project. 

     4. Copy udesc.urr and uobj.dol into UnifaceMobileDir\common\usys.

  3. Configure the application so that it can find and connect to to its resources. For more information, see [Configuring Windows CE Applications](configuringMobileApplications.md "To configure mobile applications you need to set assignment and initialization settings.").

  4. Optionally, you can deploy the application as a CAB file. For more information, see [Creating and Deploying CAB Files](creatingCABFiles.md "Most mobile applications are installed from CAB files. You can also deploy Uniface applications in this way. The CAB file can contain not only your mobile application components, but the Uniface installation.").

  5. To start your application: 

     1. Tap Start ► Programs ► Uniface. 

     1. In the command line dialog, enter the command line arguments required by your application and press OK. 

At a minimum, this is the startup shell name. 

  6. If required, you can uninstall the application. For more information, see Uninstalling and Reinstalling Uniface on Mobile Devices.

**Subtopics**

  * [Creating and Deploying CAB Files](creatingCABFiles.md)  
Most mobile applications are installed from CAB files. You can also deploy Uniface applications in this way. The CAB file can contain not only your mobile application components, but the Uniface installation.
  * [Creating DOL Files for Windows CE Applications](creatingDOLForMobile.md)  
If you are deploying a CE mobile application using the classic approach, you need to ensure that the uobj.dol does not include the glyphs that are included in a normal DOL file.

**Related Information**  

Deploy Using the Standardized Approach

[Deploying Applications](appDeployAndConfigure.md "Deploying a Uniface application entails packaging and distributing the application resources to the most appropriate locations in the infrastructure.")

Uniface Mobile Directory Structure