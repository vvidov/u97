[📋 Table of Contents](../toc.md)

---

#  Resource Manager

The Uniface Resource Manager (URM) is a command-line utility for manipulating Uniface application resources. It features zip file manipulation functions, conversion operations for updating UAR, DOL, URR, and DIS files, and support for the standardized archive directory structure and file redirection mechanisms.

Although any zip file manipulation tool can be used to package and deploy UAR files, the default Resource Manager has features that are specifically intended for Uniface:

  * Support for all Uniface zip file extensions, including .uar, .dol, .urr, .dis, and .zip

  * Operations for converting .uar, .dol, .urr, and .dis files to zip file format.

  * Uniface import and data conversion functionality

For more information, see urm.

## Important disclaimer

If not done correctly, deploying a Uniface archive can seriously damage your deployment environment. You should make sure your archive contains a consistent set of files and that deploying the archive also results in a consistent deployment environment. 

![Caution icon](../images/caution_icon.jpg)Caution:

Uniface accepts no responsibility for any damages caused by the use of the Resource Manager. Before you deploy any archive, you should stop all Uniface processes (clients, servers, and routers) and you should make an adequate backup of your deployment environment.

**Related Information**  

Update a Deployed Application