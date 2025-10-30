[📋 Table of Contents](../toc.md)

---

# Managing Development

Appplication development is often a team activity, requiring work to be appropriately split between team members who have appropriate permissions, and controlled using a source control system. Individual team members will also have personal preferences in how the organize and implement their work. Uniface provides support for controlling access to the functionality of the Development Environment, source code integration, organizing work into subsystems, and personalizing the work environment

Cross-referencing functionality enables you to analyze the impact of changes to the application during development, answering the question "what objects reference the modified object, and where are these references located?"

The documentation in this collection describes how to set Uniface access permissions and Development Environment preferences. It also covers source code control, subsystems, and organizing personal work with shortcuts.

**Subtopics**

  * Permissions System  
Uniface provides a Permissions System that controls the functions that are available to developers in the Development Environment. You can make sure that only developers using a certain user identification can develop specific areas of an application. 
  * Uniface Preferences  
Uniface lets you customize some aspects of the Uniface Development Environment, depending on your permissions. 
  * Working with Shortcuts  
Shortcuts are personal aliases to specific development objects in the Repository. They are listed on the Start Page of the Development Environment to provide fast access to your most frequently used objects.
  * [Data Export, Import, and Conversion](EXPORTING_AND_IMPORTING.md)  
Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands. 
  * Source Code Control  
A source code control system (SCCS) is software that manages source code files. Uniface can integrate with third-party source code control systems, such as PVCS, SourceSafe, or Synergy using the Uniface Source Code Control Interface (SCCI). Uniface export files are suitable for use in a third-party version control system.
  * Managing Repository Data  
When assessing the impact of application changes, organizing work, and managing data sources, the information stored in the Repository is an essential resource. Exporting repository data makes it accessible for version control and parallel development, query and analysis.
  * [Cross-Reference Data and Facilities](CROSS_REFERENCE_DATA.md)  
Cross-reference data identifies where objects are used or referenced in application sources. For example, it can identify all the components that use a specific entity, and where and how the entity is referenced (in component structure, or at a particular line in a trigger). Uniface provides facilities for generating, maintaining, reporting, and using this cross-reference information.