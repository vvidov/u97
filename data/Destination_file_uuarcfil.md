[📋 Table of Contents](../toc.md)

---

# Destination File

Name of the file when deployed on the local file system of the target platform. 

If left blank, the destination file name is the same as the source file name.

To specify a target folder name, use the Target Folder. 

To specify the target folder as an absolute path to be used in deployment, select Qualify Target File Names.

You can modify the Destination File of each file in the list, with or without a path specified both in the Select Files form and the Define Deployment Archive form. 

## Unix, VMS, and AS/400

For these target platforms, it is strongly recommended that you avoid qualifying target file names, but use the deployment utilitys assignment file to direct files to their intended target location. You can use the default Uniface path logicals or define your own logicals and use them as prefixes for destination file names.

The Uniface deployment utility (and all other Uniface programs) automatically use the Uniface logical paths USYS:, USYSADM:, USYSBIN:, and USYSLIB: when they encounter file names prefixed with these paths (for example, usysadm:my.asn). 

When files are to be deployed in directories not covered by these prefixes, do not use target paths, but rely on the deployment assignment file to put these files in their intended locations.