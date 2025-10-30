[📋 Table of Contents](../toc.md)

---

# Troubleshooting Problems in Classic Deployment 

If problems occur as the Deployment Utility executes, you can take the action indicated in the following table to solve the problem. 

Problem |  Resolution  
---|---  
Mismatch between total size of the archive file and the size given in the archive header. The Deployment Utility checks the file size supplied in the archive header with the actual file size to ensure that the Uniface archive is complete. A mismatch can occur if something went wrong with data transfer (for example, via TCP/IP).  |  Rebuild the UAR file and try again.  
Cannot write DOL and/or URR files (uobj.dol and udesc.urr) in the deployment environment. |  Check that you have access rights in the target directory.  Modify your assignment file to redirect DOL and/or URR files, for example: usys:uobj.dol d:\u8401\myproject\uobj.dol usys:*.urr d:\u8401\myproject\\*.urr  
The DOL and URR files have not been built as you expected. |  Ensure that the deployment assignment file specifies FILE_FIRST or FILE_ONLY for the $SEARCH_OBJECT and $SEARCH_DESCRIPTOR assignment settings, respectively.  
Cannot write files in the deployment environment according to the file paths specified by the assignment file. |  Check that you have access rights in the target directory.  If access is over a network, check your network settings and status, and monitor your network activity.  Modify your assignment file to redirect files, if necessary. Check the path settings in the [FILES] section of the deployment assignment file. Use absolute path names, if necessary, instead of relative path names.  
Cannot write entities in the deployment environment according to the database paths specified by the assignment file. |  Check your database paths, permissions, and security logons. If access is over a network, check your network settings and monitor your network activity. Modify your assignment file to redirect entities, if necessary. Set $IOPRINT to an appropriate value to trace the problem.  
Insufficient disk space. |  Free up disk space and try again.  

**Previous topic:** [Deploying a UAR on the iSeries](Deploy_on_the_AS400.md "Use the Uniface Deployment Utility to extract and deploy the application objects from a Uniface Deployment Archive \(UAR\) file when using classic deployment.")