[📋 Table of Contents](../toc.md)

---

# URR Files

A Uniface Runtime Repository (URR) file is a zip file that contains the descriptors needed for deployment in distributed environments. URR files are used only in classic deployment, and can be generated using the /urr command switch. 

![Note icon](../images/note_icon.gif)Note: URR files are not required when using the standardized deployment approach. Instead, descriptors are packaged in UAR files. For more information, see [Standardized Deployment](standardizedDeployment.md "In the standardized approach to application deployment, applications are packaged and deployed as Uniface archive files \(UARs\), each containing the components, descriptors, menus and other objects that need to be distributed together."). 

Table 1. Uniface URR Files File |  Contents |  Remarks  
---|---|---  
udesc.urr |  Entity descriptors for your local application models |  Includes descriptors from ULANA.DICT and USYSANA.TEXT.   
uana.urr |  Entity descriptors for globally available application models. |  Includes descriptors from USYSANA.TEXT. Allows you to determine other sources of descriptors and set the order of precedence.   
  
When classically deployed, an application searches for descriptors in the URR file that was opened at the start of the application session (either USYS:udesc.urr or USYS:uana.urr). Use the $SEARCH_DESCRIPTOR assignment file setting to determine where Uniface searches for descriptors at runtime. For more information, see [$SEARCH_DESCRIPTOR](SEARCH_DESCRIPTOR.md "Specify the search order for descriptors for classic deployment.").

If you are activating services remotely, ensure an up-to-date URR file is copied to the server or servers on which you are activating those services. 

![Note icon](../images/note_icon.gif)Note: Prior to Uniface 9.3, URR files were the _only_ file-based mechanism for distributing descriptors and used a proprietary format rather than the zip format. URR files must be regenerated for use in the current Uniface version.

**Related Information**  

[Descriptors](Descriptors.md "Descriptors are formal descriptions of entities or components that Uniface uses to control the interface to them. They include entity descriptors and component signatures. Descriptors are generated and stored either to resource files or to the Repository table ULANA.DICT, depending on how the Development Environment is configured.")

[Flow of Information from Repository to Runtime Objects](infoFlowFromDevToRuntimeRepositories.md "You can add, recreate, and copy information from the development repository to the runtime environment using command line switches.")

/urr