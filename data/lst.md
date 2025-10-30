[📋 Table of Contents](../toc.md)

---

# /lst

List the deployment destination of archived objects.

/lst

## Used With

[/uar](uar.md "Specify the Uniface deployment archive file name for the deployment utility.")

## Description

Used only with the deployment utility udeploy, and only with the /uar command line switch, the subswitch /lst lists the archived objects that will be deployed, and where they will be deployed, according to the assignment rules. 

The /lst subswitch does _not_ physically distribute the files and entities over the file paths and entity paths in the specified assignment file.

Because deployment does not actually occur, the system administrator does not need to approve the disclaimer and archive content before proceeding. 

![Tip icon](../images/tip_icon.jpg)Tip: Use the /ual switch when using the /lst command line subswitch, to check for errors.

Using this subswitch gives the administrator more insight into whether the deployment would occur in the expected target deployment environment. If it is not the right environment, the administrator could, for example, decide to use another deployment assignment file. For more information about deployment problems see [Troubleshooting Problems in Classic Deployment](Find_and_fix_deployment_problems.md "If problems occur as the Deployment Utility executes, you can take the action indicated in the following table to solve the problem.")

![Caution icon](../images/caution_icon.jpg)Caution:

Always use the /lst subswitch to verify the deployment parameters (what files and where to put them) _before_ you perform the actual deployment.