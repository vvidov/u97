[📋 Table of Contents](../toc.md)

---

# udeploy

Executable for the Uniface Deployment Utility, located in the USYSBIN:(\bin) subdirectory.

udeploy /abt | /who | /uar {GeneralSwitches} {OtherSwitches} 

## Switches

  * [/abt](abt.md "Display information about the deployment utility.")
  * /who
  * [/uar](uar.md "Specify the Uniface deployment archive file name for the deployment utility.")

GeneralSwitches:

  * /asn
  * [/dir](dir.md "Specify the working directory for a Uniface application.")
  * [/log](log.md "Provide logon information to a database or network.")
  * [/plg](plg.md "Puts messages in the specified log file.")
  * [/pri](pri.md "Specify the types of messages sent to the message frame or log file.")

OtherSwitches

  * /lst
  * /rme
  * /sil
  * /ual
  * /ver
  * [/hlp](hlp_for_udeploy.md "Display help information for the deployment utility.")

## Use

Use the Deployment Utility only if you need to deploy using the classic deployment approach. If you are deploying a Uniface application using the standardized deployment approach, use the Resource Manager. For more information, see urm.

## Description

The Uniface deployment utility udeploy runs in the deployment environment. It reads a specified Uniface archive file (UAR) and distributes its content to the appropriate places as defined in the deployment assignment file. 

You can run the deployment utility on any platform capable of a Uniface runtime environment. In other words, it does not depend on the presence of the Uniface Development Environment.

Before you deploy any archive, you should stop all Uniface processes (clients, servers, and routers) and you should make an adequate backup of your deployment environment.

Before you actually deploy an application using the deployment utility, run it first with both the /lst and the /ual command line subswitches, as a check.

## Important Disclaimer

If not done correctly, deploying a Uniface archive can seriously damage your deployment environment. You should make sure your archive contains a consistent set of files and that deploying the archive also results in a consistent deployment environment. 

![Caution icon](../images/caution_icon.jpg)Caution:

Uniface accepts no responsibility for any damages caused by the use of the deployment utility. 

**Related Information**  

[Deployment Utility](The_deployment_utility.md "The Uniface deployment utility is an executable that deploys the contents of a Uniface Deployment Archive \(UAR\) file on the target platform. It provides more limited functionality than the Uniface Resource Manager, but continues to be supported to ensure backward compatibility.")

[Deploy a UAR with the Deployment Utility](Deploy_contents_of_Archive_Deployment_file.md "Used only for classic deployment, the Deployment Utility enables you to extract and deploy the application objects from a Uniface Deployment Archive \(UAR\) file.")