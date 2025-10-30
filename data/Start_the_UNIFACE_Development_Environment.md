[📋 Table of Contents](../toc.md)

---

# Start the Uniface Development Environment

By default, the Uniface Development Environment is automatically installed and configured to use SQLite as the Repository. If you configure Uniface to use another database, the database must be running before starting the Development Environment.

To start the Uniface Development Environment in the default configuration:

  1. From the Windows Start menu, choose the Uniface Development Environment.

The command line dialog is displayed. This enables you to enter command line switches and parameters, which can be used to perform batch operations, specify a different assignment file, and so on. Uniface remembers previously used command line parameters, so you can also choose a command line from the drop-drown list.

![Uniface Development Environment Command Line Dialog](../images/commanLineDialogEmpty.png)

![Note icon](../images/note_icon.gif)Note: This dialog is displayed because the shortcut for the Uniface Development Environment specifies a ? in its command line. You can edit this shortcut or create your own with different command line switches. 

  2. Click OK to continue.

At startup, Uniface checks whether the defaults are available in the Repository. If the defaults are not found, you are prompted to import them. The defaults _must_ be loaded in your Repository. All defaults are imported from the export file udefault.xml found in the \misc folder. If you want to import an alternative set of defaults, click the Browse button to find and import them. 

**Related Information**  

[Command Line Interface](commandLineInterface.md "Uniface provides a command line interface that enables you to access many functions without actually opening the user interface. By running a Uniface executable \(such as idf.exe or uniface\) with command line switches you can compile objects, debug applications, import and export, specify assignment files, and more.")

Uniface Defaults for New Model Objects