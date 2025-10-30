[📋 Table of Contents](../toc.md)

---

# Source Code Control

A source code control system (SCCS) is software that manages source code files. Uniface can integrate with third-party source code control systems, such as PVCS, SourceSafe, or Synergy using the Uniface Source Code Control Interface (SCCI). Uniface export files are suitable for use in a third-party version control system.

Source code control systems make it possible to track the history of files as they evolve and, if need be, recall a file in a previous version. They are especially useful in managing large software applications or when working in teams. Using a third-party SCCS makes it possible to share an SCCS with other programming environments. For example, C++ and Uniface components can be managed in one system. 

Uniface supports the Microsoft Common Source Code Control Interface Specification, enabling you to integrate any SCCS that supports this interface. The SCCS functionality available within Uniface depends on the SCCS you are using, because software vendors have interpreted and implemented the MS CSCC API differently. As a result, the supported functionality and behavior vary depending on the SCCS. 

The Uniface Source Code Control Interface (SCCI) is the interface between the Uniface Development Environment and the API DLL of the source code control system.

**Subtopics**

  * Source Code Control in Uniface  
To manage Uniface source definitions in a source code control system, the definitions must be exported and imported under control of the Uniface SCC Interface (SCCI). From the Uniface Development Environment, developers can export and check in files, check out and import files to the Repository, and perform other SCCS actions.
  * Managing Uniface Sources in a Source Code Control System  
You can manage Uniface sources in a third-party source code control system making team development possible. 
  * [SCCI Errors](SCCI_errors.md)  
The Uniface SCCI is an interface to your choice of source code control system (SCCS), it allows actions to be performed on sources without first checking the current state of the source. 

**Related Information**  

[Configuring Uniface to Use the Source Code System](IntegratingAnSCCSwithUniface.md "When integrating a source code control system \(SCCS\) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files.")