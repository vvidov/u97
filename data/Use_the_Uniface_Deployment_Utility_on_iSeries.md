[📋 Table of Contents](../toc.md)

---

# Run the Uniface Deployment Utility on iSeries

For the classic deployment approach, you deploy a Uniface archive file (UAR) containing components, signatures, or an entire application using the Uniface Deployment Utility (UDEPLOY). 

  1. Make the deployment archive accessible to the utility. To do so, do one of the following:

     * Perform FTP in binary mode to transfer it into a physical file member or into an IFS directory.

     * Transfer it into an IFS directory on your iSeries; use Microsoft Explorer on a PC to drag and drop the archive into a shared IFS directory.

  2. If necessary, modify the UDEPLOY assignment file to direct all files to the IFS.

When you are deploying an archive, the default is to place the objects into the current library. Object extensions such as .frm, .svc or .urr become file names, and the rest of the object name becomes the member name. For example, myform.frm becomes member MYFORM in physical file FRM. If such a form has a long name, for example, myverylongnamedform.frm, then the name cannot be used as a member name, and deployment will fail. Also, if you have, for example, an XML file with lines longer than the record length of the XML physical file, lines get wrapped, and the XML file might not work.

To avoid these types of problems during deployment, you can deploy all objects into an IFS directory by modifying the UDEPLOY assignment file to redirect all files to the IFS. If you do so, you must also update the application assignment files so that the application will look for these files in the IFS.

![Tip icon](../images/tip_icon.jpg)Tip:  If you modify the USYS assignment file member instead of UDEPLOY before deploying, both the deployment utility and the deployed application will automatically use the same IFS location for these objects.

  3. From the command line, enter the following:
         
         CHGCURLIB UNIFxxxx
         CALL  UDEPLOY PARM('arg1' 'arg2')

All arguments you provide to the UDEPLOY must be enclosed in single quotes. For example:
         
         CALL UDEPLOY PARM('/hlp')

This causes UDEPLOY to print a short message about the Uniface Library in its joblog.

**Related Information**  

[Deployment Utility](The_deployment_utility.md "The Uniface deployment utility is an executable that deploys the contents of a Uniface Deployment Archive \(UAR\) file on the target platform. It provides more limited functionality than the Uniface Resource Manager, but continues to be supported to ensure backward compatibility.")