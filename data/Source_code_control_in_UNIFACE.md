[📋 Table of Contents](../toc.md)

---

# Source Code Control in Uniface

To manage Uniface source definitions in a source code control system, the definitions must be exported and imported under control of the Uniface SCC Interface (SCCI). From the Uniface Development Environment, developers can export and check in files, check out and import files to the Repository, and perform other SCCS actions.

The Uniface Development Environment stores its data in a database repository in which each change to an object overwrites the previous version when the object is saved. In contrast, source code control systems manage data in files. In a 3GL development environment, this is no problem, because most 3GL systems are file-based. In a repository-based environment, there are additional complications arising from the use of DBMSs for repository storage. 

The connection between files managed by the SCCS and Uniface Repository objects (that are DBMS-based) is the import/export functionality of Uniface and the Uniface SCC Interface (SCCI). The combined functionality enables you to check out files, import the checked-out data into the Repository, and finally to retrieve the data into the Uniface editor. 

Files are maintained in the SCCS project work area, where they can be checked in and out by the SCCS, and imported and exported from the Uniface Development Environment. 

Figure 1. Data Exchange Between Uniface and an SCCS  
![Data Exchange Between Uniface and an SCCS](../images/UnifaceSCCI.jpg)

Developers can control these actions from the Source Code Control Manager (and from Uniface editors) after Uniface has been configured to work with the SCCS. Project managers can configure the Uniface-SCCS integration using the system and clustering preferences. This enables them to specify the SCCS and its work area, naming conventions and contents (clusters) for export files, and user permissions.

**Related Information**  

[Configuring Uniface to Use the Source Code System](IntegratingAnSCCSwithUniface.md "When integrating a source code control system \(SCCS\) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files.")

Using a Source Code Control System in Uniface