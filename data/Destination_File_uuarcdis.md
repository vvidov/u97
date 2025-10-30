[📋 Table of Contents](../toc.md)

---

# Destination File

For file objects only, the destination of the file as specified when the file was added to the archive list. 

The destination is the name, with or without a path specified, of the file as it will be deployed by the deployment utility on the target platform.

You can change the file name, with or without a path specified, of each file object in the archive list.

Note that the deployment utility udeploy does not create directories on the fly. If you have not set up the proper environment on the target platform, the utility will report errors in situations that it cannot resolve, such as locked files, read-only files, nonexistent directories, and so on.

For more information about specifying file destinations, see [Define and Create UAR Files in the Development Environment](Define_the_Deployment_Archive_file.md "Before deploying a Uniface application, you need to create a Uniface Archive \(UAR\) file containing the runtime files.") and Destination File