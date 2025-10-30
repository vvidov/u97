[📋 Table of Contents](../toc.md)

---

# /uar

Specify the Uniface deployment archive file name for the deployment utility.

/uar=ArchiveFileName {/asn= DeploymentAssignmentFile } {/lst } {/rme} {/sil} {/ual} {/ver}

## Switches

  * /asn

  * /lst

  * /rme

  * /sil

  * /ual

  * /ver

## Description

The /uar command line switch is used only with the Uniface deployment utility udeploy to specify the name of the input archive file that contains the objects to be deployed by the utility. The archive file ArchiveFileName must be a valid archive file produced by the Define Deployment Archive form.

**Related Information**  

udeploy

[Deployment Utility](The_deployment_utility.md "The Uniface deployment utility is an executable that deploys the contents of a Uniface Deployment Archive \(UAR\) file on the target platform. It provides more limited functionality than the Uniface Resource Manager, but continues to be supported to ensure backward compatibility.")