[📋 Table of Contents](../toc.md)

---

# Deploying a UAR on the iSeries

Use the Uniface Deployment Utility to extract and deploy the application objects from a Uniface Deployment Archive (UAR) file when using classic deployment.

## Before You Begin

Before deploying a Uniface application on iSeries, be aware of the following:

  * UARs that are to be deployed on the iSeries should have an archive name that is not longer than 10 characters, and uses only letters and digits.

  * The UAR must have been created with the same $LANGUAGE setting as your Uniface installation, otherwise text files that contain characters besides font 0 might not be restored correctly. For more information, see $LANGUAGE.

  * The Uniface logical prefixes USYS:, USYSADM:, USYSBIN:, and USYSLIB: resolve to the Uniface installation library. 

On the iSeries, Unix, and VMS, you can set environment variables named USYS, USYSADM, USYSBIN, and USYSLIB, to alter these locations, which UDEPLOY (and all other Uniface programs) automatically use when encountering file names prefixed with USYS:, USYSADM:, and so on. When files are to be deployed in directories not covered by one of these prefixes, do not use target paths, but rely on the assignment file to put these files in their correct locations. Example assignment file settings should be included in the Readme that the deployer should set.

Paths that are valid on Windows, Unix, and VMS, might not be valid on iSeries, for example ../project. When you use such paths in your archive, they will be converted to IFS:../project at deployment time, which is probably not the intention.

To run the Uniface Deployment Utility on iSeries (UDEPLOY), use the following syntax: 

     CALL UDEPLOY PARM('arg1' 'arg2' ...)

Table 1. UDEPLOY Arguments Switch |  Description |  Value  
---|---|---  
/uar= |  Specifies the Uniface Archive file name Mandatory for all, except /abt and /hlp |  String containing the path (optional) and name of the input archive file   
/asn= |  Specifies the assignment file to be used for deploying the individual application objects and files If not present, default is udeploy.asn.  |  String containing the path (optional) and .asn file name   
/abt |  Displays information about the deployment utility |   
/dir= |  Specifies the working directory for the current execution. Works only for IFS paths, for example /dir=IFS:.  Changing the current library is not supported, so /dir=LIB does not work, but /dir=IFS:/home/my_directory does work. When you use the /dir=IFS: switch, the current directory of your interactive session will have been altered after UDEPLOY has finished. |    
/hlp |  Displays help information about the command line switches |   
/log |  Provides logon information to a database or network |  See /log  
/lst |  Displays what files will be put where, according to the assignment rules. Actual deployment does _not_ occur. |   
/rme |  Extracts Readme information and stores it in ArchiveName.rme |   
/sil |  Performs silent deployment ![Caution icon](../images/caution_icon.jpg)Caution: The deployment utility will _not_ display disclaimers and will _not_ ask questions prior to deploying the archive. |   
/ual |  Logs activity and error messages to a file UAL with a member name the same as the archive name in the current job CCSID |   
/ver |  Displays the Uniface version of the archive |   
  
Note the following:

  * Each argument must be enclosed in single quotes, otherwise they are converted to uppercase, or they cause errors such as 'illegal characters on the command line'. 

  * Deployment files that have path names that do not fit the library system naming conventions, for example, ../file.txt, or a/b/c/file.txt, are assumed to be IFS paths; IFS: is implicitly prefixed, as /lst will show.

  1. Set the current library to the Uniface installation library so dynamically loaded service programs can be found.

Uniface components for which no redirections exist in the assignment files are placed in the current library.

  2. Ensure the CCSID of the current job is the same as the $SYS_CHARSET of the Uniface installation. For more information, see $SYS_CHARSET.

  3. Edit the udeploy.asn and ensure that: 

     * $LANGUAGE or $SYS_CHARSET values in udeploy.asn are the same as the values in the assignment files of the Uniface installation.

     * Objects are directed to the correct deployment locations.

  4. Make the Uniface deployment archive available to UDEPLOY. 

     * If the archive is on CD or DVD, insert the disc into the drive of your iSeries, and use the /uar=IFS:/QOPT/CDLabel/PathtoArchive command line argument in the CALL UDEPLOY statement.

     * If the archive is on a Windows system, map an IFS share as a drive on your Windows system, and drag and drop the archive in the Windows Explorer to copy it into the IFS. Then use the /uar=IFS:IFSPath command line argument to access the archive.

     * Alternatively, use FTP to transfer the archive to your iSeries system, but make sure that you FTP in binary mode. It is also recommended that you FTP to an IFS file, instead of into a member in the library system. If you do chose to FTP into a member in the library system, make sure that you use the proper file naming convention, for example put my_uar.uar MY_LIB/UAR.MY_UAR

This creates file UAR with member MY_UAR, which the deployment utility can access using the /uar=my_lib/my_uar.uar switch. Note the different order of UAR.MY_UAR for FTP versus my_uar.uar for UDEPLOY.

  5. Extract and read the Readme first to see if there are additional deployment instructions, for example, the need for specific assignment file settings.
         
         CALL UDEPLOY PARM('/uar=mydeploy.uar' '/rme')

Using /rme creates a file RME containing the Readme information. It has a member name that is the same as the archive name in the current job CCSID. The CCSID of the current job must be the same as $SYS_CHARSET in the assignment file.

  6. Display the contents of the archive file to check where objects will be deployed according to the rules of the given assignment file. 

For example, to list the contents of the archive file my_uar.uar that resides in the IFS in the current directory:
         
         CALL UDEPLOY PARM('/uar=IFS:my_uar.uar' '/lst')

  7. If required, correct the assignment file

  8. Start the deployment process and log all messages:
         
         CALL UDEPLOY PARM('/uar=mydeploy.uar' '/asn=deploy.asn' '/ual')

The default assignment files that UDEPLOY read, are udeploy.asn (or the one specified in the /asn switch), and then usys.asn.

As the deployment utility runs, it displays progress messages and error messages. If you specify the /ual subswitch, the utility also writes the messages to the log file. 

  9. Answer the screen prompt about whether you want to proceed with deployment.

**Previous topic:** [Deploy a UAR with the Deployment Utility](Deploy_contents_of_Archive_Deployment_file.md "Used only for classic deployment, the Deployment Utility enables you to extract and deploy the application objects from a Uniface Deployment Archive \(UAR\) file.")

**Next topic:** Troubleshooting Problems in Classic Deployment

**Related Information**  

Deploying a UAR on the iSeries

Deployment Utility

udeploy