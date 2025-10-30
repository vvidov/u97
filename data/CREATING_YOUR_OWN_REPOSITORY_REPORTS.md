[📋 Table of Contents](../toc.md)

---

# Create Custom Repository Reports

The Repository Viewer provides some predefined repository reports, but you can also create your own.

To create your own Repository views:

  1. Install the Uniface meta dictionary in a development environment separate from your normal project environment. From the command line, enter the following: /ins meta.

  2. Create a report component using the Report Editor. 

To avoid confusion, it is recommended that report names do not start with the prefixes U, IDF, or PV. If you create a form (using the Form Editor), it must be modal.

![Caution icon](../images/caution_icon.jpg)Caution:

To protect the contents of the Repository, it is highly recommended that any report or form that accesses Repository entities should have type Limited. 

  3. Copy your report to your project development environment and make the reports signature available to that environment (for example, by using the /urr switch, or by exporting the signature information from the Repository).

  4. In your project's development environment, choose Utilities ► Preferences ► System Lists and select the Personal Viewers system list. 

  5. In the Define System List: Personal Viewers form, click New to add a new entry to the list of reports.

  6. In the Value field of the new entry, enter the name of your report, and in the Representation field, enter a descriptive title for your report. 

  7. Rebuild uobj.dol to include your report in the System List. 

  8. Choose Utilities ► Repository Viewer and choose Personal Views. 

  9. Select the report and click Choose to run it.

**Related Information**  

Meta Dictionary

System Lists