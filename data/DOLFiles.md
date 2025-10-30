[📋 Table of Contents](../toc.md)

---

# Application Deployment Files

Application files can reside on servers and on clients.

Uniface deployment files can include:

  * UAR (Uniface Archive) filescan contain all components, objects, and descriptors in zip file with a fixed directory structure

  * DOL (Deployment Object Library) filescontain compiled global objects such as menus, messages, and compiled images for classic deployment

  * URR (Uniface Runtime Repository) filescontain component signatures and descriptors for classic deployment

  * Resource filescomponents, other compiled objects, and various files

Deployment files can reside on servers and on clients. For example, forms that are used by multiple clients are usually located on a central server and services are often located on fast servers rather than on clients. If you are activating services remotely, you must ensure that up-to-date signatures are available (in UAR files or URR files) on the servers on which the services are activated. Component files can be deployed on the file system or in UAR files.

Files that are frequently used should be placed locally. This certainly applies to DOL and URR files, but is also worth considering for forms and services, whether in UAR files or not. Although this duplicates files in multiple locations, it can improve performance. 

**Related Information**  

[UAR Files](deploymentArchives.md "A Uniface Deployment Archive \(UAR\) file is compressed file containing application resources, such as compiled components, global objects, descriptors, and other application files.")

DOL Files

URR Files

Standardized Directory Structure