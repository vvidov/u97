[📋 Table of Contents](../toc.md)

---

# Managing Repository Data

When assessing the impact of application changes, organizing work, and managing data sources, the information stored in the Repository is an essential resource. Exporting repository data makes it accessible for version control and parallel development, query and analysis.

You can: 

  * Generate repository reports and Proc listings. For more information, see [Generate Repository Reports](GENERATING_REPOSITORY_VIEWS.md) and [Generate and View Proc Listings](generateAndViewProcListing.md "You can configure Uniface to generate Proc listings by setting Preferences in the Development Environment, setting the $LISTING_LEVEL assignment setting, or using the /lis command line switch.").

  * Use third-party version control systems and enable parallel development.

    * Parallel Application Development

    * Managing Uniface Sources in a Source Code Control System

  * Standardize Repository Exports Using Shortcuts

  * Export and query the resulting XML files to analyze the data or evaluate application changes. For more information, see Search XML Export Files.

**Subtopics**

  * Parallel Application Development  
In the Uniface Development Environment, Repository objects in a shared Repository are locked to a single users. For example, a large component with many operations and other features is locked to a single user. Import and export features can be used to enable parallel development on a component.
  * Search XML Export Files  
XML files are structured documents that are suited to searches, particularly those using pattern-matching techniques. Both structural and textual patterns can be used as the basis of a search. Structural patterns can be found by searching with logical operators, such as AND, OR, and NOT. Textual patterns can be found using wildcards. These techniques can be combined to create powerful search techniques.
  * Standardize Repository Exports Using Shortcuts  
Standard exports from several separate Uniface environments can be a requirement in complex development projects. For example, if the work of several teams is merged at the end of development, it is essential that each team exports their work identically. To ensure that all developers use the same standard export criteria you can create export shortcuts.

**Related Information**  

[Generate Repository Reports](GENERATING_REPOSITORY_VIEWS.md)