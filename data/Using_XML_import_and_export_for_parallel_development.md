[📋 Table of Contents](../toc.md)

---

# Parallel Application Development

In the Uniface Development Environment, Repository objects in a shared Repository are locked to a single users. For example, a large component with many operations and other features is locked to a single user. Import and export features can be used to enable parallel development on a component.

Parallel development techniques also enable private workspaces and builds. Developers can test their work by creating an executable that incorporates only their own changes to the application.

Figure 1. Parallel Development  
![Graphical content.](../images/parallel_development.jpg)

To enable parallel development on a component: 

  1. Export the Repository object requiring parallel development.

![Note icon](../images/note_icon.gif)Note: The XML export files may be stored in a third-party source control system. 

  2. Allocate work on clearly defined, separate areas of the component to development groups.

For example, two developers work on a component named WEB_HITS. One developer works on an operation named numVisitors, and the other developer works on another operation, trackBannerAdvertising. Both developers check out WEB_HITS from the version control system and modify the component.

  3. Export files of the component after development is completed. Each developer or team creates a separate export file using the same export criteria.

To ensure that all teams use the same export criteria, it can be helpful to create a shortcut to a standard export setup.

  4. Using a file comparison program, merge the files. This creates a new XML file for the component containing the latest development work.

  5. Import the merged file into a test Repository. After successful testing of the merged component, check the component into the version control system.

**Related Information**  

[Source Code Control in Uniface](Source_code_control_in_UNIFACE.md "To manage Uniface source definitions in a source code control system, the definitions must be exported and imported under control of the Uniface SCC Interface \(SCCI\). From the Uniface Development Environment, developers can export and check in files, check out and import files to the Repository, and perform other SCCS actions.")

[Standardize Repository Exports Using Shortcuts](Standardizing_repository_exports_using_shortcuts.md "Standard exports from several separate Uniface environments can be a requirement in complex development projects. For example, if the work of several teams is merged at the end of development, it is essential that each team exports their work identically. To ensure that all developers use the same standard export criteria you can create export shortcuts.")