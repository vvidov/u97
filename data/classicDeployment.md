[📋 Table of Contents](../toc.md)

---

# Deploy Using the Classic Approach

![Note icon](../images/note_icon.gif)Note: It is recommended that you use the standardized deployment rather than classic deployment. Use classic deployment only if you have an existing Uniface application can be migrated and deployed as they always have been. 

  1. In the Development Environment, create a Uniface Archive (UAR) file containing all the application files, including the compiled components, DOL, and URR files. For more information, see Define and Create UAR Files in the Development Environment.

  2. Create an assignment file called udeploy.asn for the Deployment Utility. It must specify the target locations of application resources. 

  3. If required, generate DOL and URR files using the /dol and /urr command line switches.

![Note icon](../images/note_icon.gif)Note: This is not required if $SEARCH_OBJECT and $SEARCH_DESCRIPTOR in the udeploy.asn file are set to FILE_FIRST or FILE_ONLY, or if $SEARCH_RESOURCES is set to resources_only. 

  4. Move or copy the application UAR to the deployment area. This is not necessarily the same as the runtime environment.

  5. Stop the Uniface runtime environment (clients and Uniface Servers), if it is running.

  6. Run the Deployment Utility to unpack the UAR. For more information, see Deploy a UAR with the Deployment Utility.

  7. Customize the client and server environments using configuration files. 

The [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.") assignment setting must be set to resources_excluded. (This is implicitly so if both the $SEARCH_RESOURCES and [RESOURCES] section are not present in the file.)

  8. Update any changed database definitions and/or any non-Uniface definitions.

  9. Start or restart the runtime environment, if it was stopped.

**Subtopics**

  1. Create or Update the DOL File  
For classic deployment, create or update the uobj.dol file before distributing and deploying an application. You can do so from the Uniface Development Environment or using the /dol command line switch.
  2. Deploy a UAR with the Deployment Utility  
Used only for classic deployment, the Deployment Utility enables you to extract and deploy the application objects from a Uniface Deployment Archive (UAR) file. 
  3. Deploying a UAR on the iSeries  
Use the Uniface Deployment Utility to extract and deploy the application objects from a Uniface Deployment Archive (UAR) file when using classic deployment.
  4. Troubleshooting Problems in Classic Deployment  
If problems occur as the Deployment Utility executes, you can take the action indicated in the following table to solve the problem. 

**Related Information**  

[Classic Deployment](classicDeployment.md "The classic deployment approach stores runtime objects in a variety of formats and locations. It is less compact and more complicated to use than the standardized approach.")

Standardized Deployment

Configuring Applications

Troubleshooting Problems in Classic Deployment