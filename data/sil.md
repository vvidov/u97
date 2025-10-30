[📋 Table of Contents](../toc.md)

---

# /sil

Perform silent deployment.

/sil

## Used With

[udeploy](udeploy.md "Executable for the Uniface Deployment Utility, located in the USYSBIN:\(\\bin\) subdirectory.")

[/uar](uar.md "Specify the Uniface deployment archive file name for the deployment utility.") (Deployment Utilty)

## Description

When used with udeploy, no disclaimer is displayed and you are not prompted for confirmation to proceed. 

![Note icon](../images/note_icon.gif)Note: With udeploy, it is highly recommended that you also use the /ual command line subswitch so that actions are written to the log file ArchiveFile.ual. If errors occur, such as the archive cannot be deployed, they are also written to the log file. If you do not use the /ual subswitch for a silent deployment, there is no output at all.