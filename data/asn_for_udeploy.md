[📋 Table of Contents](../toc.md)

---

# /asn

Specify the assignment file to be used for deployment.

/asn=DeploymentAssignmentFile

## Used With

[/uar](uar.md "Specify the Uniface deployment archive file name for the deployment utility.")

## Description

Used only with the deployment utility udeploy, /asn specifies the assignment file to be used for deploying the objects in the archive file, which must be specified with the /uar command line switch.

If /asn is not present, or the specified DeploymentAssignmentFile cannot be found, udeploy looks for a file named udeploy.asn. 

**Related Information**  

[udeploy](udeploy.md "Executable for the Uniface Deployment Utility, located in the USYSBIN:\(\\bin\) subdirectory.")