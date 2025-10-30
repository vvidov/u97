[📋 Table of Contents](../toc.md)

---

# Deploy a UAR with the Deployment Utility

Used only for classic deployment, the Deployment Utility enables you to extract and deploy the application objects from a Uniface Deployment Archive (UAR) file. 

## Before You Begin

Before you deploy any archive, you should stop all Uniface processes (clients, Uniface Servers, and Uniface Routers) and you should make an adequate backup of your deployment environment.

When installing on iSeries, you must make specific preparations before deploying the archive as described in Deploying a UAR on the iSeries

The deployment utility is an executable that you run from the command line using command line switches; it does not require the Uniface Development Environment. Use it only when you are using the classic deployment approach. For standardized deployment, use the Uniface Resource Manager. For more information, see Resource Manager. 

![Caution icon](../images/caution_icon.jpg)Caution:

If not done correctly, deploying a Uniface archive can seriously damage your deployment environment. You should make sure your archive contains a consistent set of files and that deploying the archive also results in a consistent deployment environment. Run the deployment utility first with the /lst command line sub-switch before you perform the actual deployment. For more information, see /lst.

Uniface accepts no responsibility for any damages caused by the use of the deployment utility. For more information, see Deployment Utility.

The following steps take you through a simple deployment scenario, using a UAR file called mydeploy.uar. 

  1. Ensure that the deployment assignment file is correctly configured to direct objects to the correct deployment locations.

  2. Request information about the Uniface deployment utility itself. Enter the following:
         
         udeploy /abt

  3. Request help information:
         
         udeploy /hlp

  4. Extract the Readme text from the archive file and write it to mydeploy.rme:
         
         udeploy /uar=mydeploy.uar /rme

  5. Display the contents of the archive filewhat application objects would be deployed, and where they would be deployed, according to the rules of the given assignment file.
         
         udeploy /uar=mydeploy.uar /asn=deploy.asn /lst

  6. Examine the output of this file to ensure that it is correct.

  7. If required, correct the assignment file

  8. Start the deployment process and log all messages:
         
         udeploy /uar=mydeploy.uar /asn=deploy.asn /ual

As the deployment utility runs, it displays progress messages and error messages. If you specify the /ual sub-switch, the utility also writes the messages to the log file mydeploy.ual. 

  9. Answer the screen prompt about whether you want to proceed with deployment.

The utility unpacks and distributes all objects in the UAR into the locations specified in the deployment assignment file.

A new DOL file is generated if $SEARCH_OBJECT is set to FILE_FIRST or FILE_ONLY. For more information, see $SEARCH_OBJECT.

A new URR file is generated if $SEARCH_DESCRIPTOR is set to FILE_FIRST or FILE_ONLY. For more information, see $SEARCH_DESCRIPTOR.

**Previous topic:** Create or Update the DOL File

**Next topic:** Deploying a UAR on the iSeries

**Related Information**  

Deployment Utility

udeploy

Deploying a UAR on the iSeries