[📋 Table of Contents](../toc.md)

---

# Deploy Using the Standardized Approach

  1. Optionally, configure the Development Environment to store compiled objects as resource files. In idf.asn, specify a location using the [$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") setting. Then compile all objects.
         
         ;IDF.ASN
         $RESOURCES_OUTPUT = MyResources

You can even specify a Uniface archive (UAR) file if you want to compile directly to a UAR file. 
         
         ;IDF.ASN
         $RESOURCES_OUTPUT = MyResources.uar

The directory (or UAR) is automatically created. If a full path is not specified, it is located in the working directory. Compiled objects are stored in fixed subdirectories in the MyResources directory. 

  2. If you specified $RESOURCES_OUTPUT as a directory, package the resources into one or more UAR files. See [Define and Create UAR Files in the Development Environment](Define_the_Deployment_Archive_file.md "Before deploying a Uniface application, you need to create a Uniface Archive \(UAR\) file containing the runtime files.").

  3. As required, you can split the UAR file into multiple UAR files or add non-Uniface files to a UAR file using the Resource Manager. 

Alternatively, you can also use a third-party compression utility. For example, WinZip allows you to drag and drop files into the archive file. 

![Caution icon](../images/caution_icon.jpg)Caution:

You must ensure that the directory structure conforms to the structure expected by Uniface. Otherwise, Uniface cannot locate the resources it needs at runtime. 

For example, to put objects in different files according to the type of file:
         
         urm split MyApp.uar -components 
         urm split  MyApp.uar -global 
         urm split  MyApp.uar -references 

  4. Install and configure the Uniface runtime environment, if this has not already been done. For more information, see Installing and Configuring Uniface.

  5. If required, stop any running Uniface Router, Uniface Servers, and clients.

![Note icon](../images/note_icon.gif)Note: When updating a deployed application, this may not be necessary. See Update a Deployed Application.

  6. Copy the UAR files to the target locations in the runtime environment.

  7. Edit the application assignment file. Add a [[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.") section to specify the locations of the UAR files. Set the search order using the [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.") setting.

For example:
         
         ;myapp.asn
         [SETTINGS]
         $SEARCH_RESOURCES = resources_only
         
         [RESOURCES]
         c:\myapp\myappUpdate1.uar
         c:\myapp\myappMain.uar
         c:\myapp\usys.uar
         c:\myapp\usys@usa.uar
         c:\myapp\usysicon.uar

  8. Further customize the client and server environments using configuration files. 

If the application integrates non-Uniface components or requires other files, additional configuration and deployment may be required. 

  9. Start or restart the runtime environment, if it was stopped.

**Related Information**  

Standardized Deployment

Installing and Configuring Uniface

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")