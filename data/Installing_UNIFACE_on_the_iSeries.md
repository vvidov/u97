[📋 Table of Contents](../toc.md)

---

# Installing Uniface on the iSeries

The Uniface installation program and related files are provided in a self-extracting zip file, which must be extracted to an IFS share. 

For details, refer to the readme.htm file.

  1. Satisfy all requirements for installation on the iSeries. For more information, see iSeries Installation Requirements.

  2. Create a user profile for the owner of the Uniface product objects. For more information, see [Create an Installation User Profile](Create_a_user_profile.md "You must have a user profile that has restore authority on the iSeries system. The iSeries restore commands RSTLIB and RSTOBJ are usually shipped with a public authority level of *EXCLUDE.").

  3. Ensure that there is a TCP/IP port available, that TCP/IP is running, and that the domain is correctly configured. For more information, see Ensure TCP/IP Connectivity.

  4. Extract the distribution files to an IFS share on the iSeries and restore the installer. For more information, see Prepare to Install on iSeries.

  5. Install Uniface Distributed License Management (DLM), if necessary, and configure the license. For more information, see the Uniface DLM Installation and Configuration Guide (DLMInstall.pdf).

  6. Install the Uniface product. For more information, see Install Uniface on iSeries.

**Subtopics**

  * iSeries Installation Requirements  

  * [Create an Installation User Profile](Create_a_user_profile.md)  
You must have a user profile that has restore authority on the iSeries system. The iSeries restore commands RSTLIB and RSTOBJ are usually shipped with a public authority level of *EXCLUDE. 
  * Ensure TCP/IP Connectivity  

  * Prepare to Install on iSeries  
You need to extract the contents of the Uniface self-extracting zip file to an IFS (Integrated File System) share on iSeries and restore the installer. 
  * Install Uniface on iSeries