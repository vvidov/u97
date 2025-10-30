[📋 Table of Contents](../toc.md)

---

# Configuring the Uniface IDE

You can configure the Uniface IDE to use you preferred database as a Repository, set user preferences, and configure SCCS integration.

  1. If you use a database other than SQLite as the Repository, edit the dbms.asn file to configure the database connector for your database. For more information, see Configuring the Database Connector.

  2. To set the preferences for the IDE, see Setting Development Preferences and Setting Preferences for the Server Page Layout Editor.

  3. Optionally, configure the location of application objects during development using the $RESOURCES_OUTPUT setting. 

The application file locations established here can also be used to set up the resource locations in the deployed application.

  4. Optionally, set up your own environment for developing applications, including a program group, customized assignment files, and shortcuts that include command line switches and parameters customized for your environment. 

For more information, see [Command Line Interface](commandLineInterface.md "Uniface provides a command line interface that enables you to access many functions without actually opening the user interface. By running a Uniface executable \(such as idf.exe or uniface\) with command line switches you can compile objects, debug applications, import and export, specify assignment files, and more.") and [Configuration Files](configurationFiles.md "Uniface configuration files include assignment files, initialization files, and web application files.").

  5. Optionally, use shortcuts within the Uniface Development Environment to quickly access specific objects. For more information, see Working with Shortcuts.

  6. If you work as part of development team, it may be necessary to integrate a source code control system. For more information, see Managing Development.

**Subtopics**

  * Start the Uniface Development Environment  

**Related Information**  

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")