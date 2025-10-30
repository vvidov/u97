[📋 Table of Contents](../toc.md)

---

# iSeries Installation Requirements

To install Uniface on iSeries, you need to be familiar with the iSeries environment and system setup. You require iSeries training equivalent to at least the IBM AS/400 system operator workshop. Some components will be installed in the Integrated File System, so a working knowledge of the IFS is also required. 

You should also be familiar with the function and use of the Uniface Router and Uniface Server. For more information, see Uniface Router and Uniface Server.

Table 1. Software and System Requirements Requirement |  Description  
---|---  
OS/400 Operating System version number and release |  The iSeries system must be at the i5/OS V5R3 level, or higher.  An OS/400 problem pertaining to DB2 trigger firing has been identified for V5R2 and V5R3, registered at IBM under APAR SE19490. Because these triggers are defined outside Uniface, you must apply SI17658 on V5R2 or SI17612 on V5R3 to insure that it fires correctly when Uniface performs database operations.  
Disk space |  200 MB during installation. The installed software uses approximately 118 MB of disk space (after installation has finished and you have logged off, or cleared QTEMP). If you use the self-extracting executable, the extracted Uniface distribution requires an additional 100 MB of disk space.  
Licensing Information |  Uniface uses Distributed License Management for license management. This product is provided on the Uniface in the e-distribution. You must install DLM before you can use Uniface; the recommended order of installation is install DLM first, then configure a license, then install Uniface.  
Installation user profiles |  You must have a user profile that has restore authority on the iSeries system. The iSeries restore commands RSTLIB and RSTOBJ are usually shipped with a public authority level of *EXCLUDE. For more information, see [Create an Installation User Profile](Create_a_user_profile.md "You must have a user profile that has restore authority on the iSeries system. The iSeries restore commands RSTLIB and RSTOBJ are usually shipped with a public authority level of *EXCLUDE.").  
Installation library and directory in the Integrated File System |  Identify a library name that will contain the Uniface product objects. The default library name is UNIFUVersion. In this documentation, UNIFxxxx is used as an example library name.   
TCP/IP connectivity |  Ensure that there is a TCP/IP port available for use by the Uniface Router. Uniface uses a default TCP/IP port number of 13001. For more information, see Ensure TCP/IP Connectivity.  
  
![Note icon](../images/note_icon.gif)Note:  The OS/400 commands presented in this documentation are based on an unmodified iSeries system. Local modifications and standards can affect actual command usage. Consult your local site administrator for details about your system. The DB2 Query Manager and SQL Development Kit (57xx-ST1) is needed to run the STRSQL and RUNSQLSTM CL commands. The Websphere Application Development Tool Set (57xx-WDS) is needed to run the STRPDM and STRSEU CL commands.