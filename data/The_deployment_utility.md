[📋 Table of Contents](../toc.md)

---

#  Deployment Utility

The Uniface deployment utility is an executable that deploys the contents of a Uniface Deployment Archive (UAR) file on the target platform. It provides more limited functionality than the Uniface Resource Manager, but continues to be supported to ensure backward compatibility. 

You can run the deployment utility on any platform capable of a Uniface runtime environment; it does not depend on the presence of the Uniface Development Environment.

The deployment utility has the following features:

  * Pre-deployment checks before actually performing the deploymentif it detects a major problem with the input archive file, such as a corrupt archive file, the utility stops execution. If it detects a minor problem, such as a mismatch between the version of the archive file and that of Uniface in the deployment environment, it issues a warning message and continues. You can use the /ual command line subswitch to write progress messages and possible error messages to the log file ArchiveFile.ual.

  * Merge functionality for DOL filesit reads the [$SEARCH_OBJECT](SEARCH_OBJECT.md "Specify the order of searching for compiled objects in classic deployment.") setting from the assignment file. If this is set to FILE_FIRST or FILE_ONLY, the content of UOBJ.TEXT is merged with USYS:uobj.dol to produce a new uobj.dol file. If objects exist both in the database and in the original uobj.dol, the objects in UOBJ.TEXT take precedence. If $SEARCH_OBJECT is not present, the utility behaves as if $SEARCH_OBJECT=FILE_ONLY. 

  * Merge functionality for URR filesit reads the [$SEARCH_DESCRIPTOR](SEARCH_DESCRIPTOR.md "Specify the search order for descriptors for classic deployment.") setting from the assignment file. If this is set to FILE_FIRST or FILE_ONLY, the content of USYSANA.TEXT is merged with USYS:udesc.urr to produce a new udesc.urr file. If objects exist both in the database and in the original udesc.urr, the objects in USYSANA.TEXT take precedence. If $SEARCH_DESCRIPTOR is not present, the utility behaves as if $SEARCH_DESCRIPTOR=FILE_ONLY. 

For more information, see udeploy.

## Important Disclaimer

If not done correctly, deploying a Uniface archive can seriously damage your deployment environment. You should make sure your archive contains a consistent set of files and that deploying the archive also results in a consistent deployment environment. 

Before you deploy any archive, you should stop all Uniface processes (clients, servers, and routers) and you should make an adequate backup of your deployment environment.

![Caution icon](../images/caution_icon.jpg)Caution:

Uniface accepts no responsibility for any damages caused by the use of the deployment utility. 

**Subtopics**

  * [Syntax Mapping From udeploy to urm](SyntaxMappingFromUdeployToUrscmgr.md)  
The Uniface Resource Manager provides more functionality and a different syntax than the Deployment Utility. 

**Related Information**  

[Deploy a UAR with the Deployment Utility](Deploy_contents_of_Archive_Deployment_file.md "Used only for classic deployment, the Deployment Utility enables you to extract and deploy the application objects from a Uniface Deployment Archive \(UAR\) file.")

[Resource Manager](ResourceManager.md "The Uniface Resource Manager \(URM\) is a command-line utility for manipulating Uniface application resources. It features zip file manipulation functions, conversion operations for updating UAR, DOL, URR, and DIS files, and support for the standardized archive directory structure and file redirection mechanisms.")

[Syntax Mapping From udeploy to urm](SyntaxMappingFromUdeployToUrscmgr.md "The Uniface Resource Manager provides more functionality and a different syntax than the Deployment Utility.")