[📋 Table of Contents](../toc.md)

---

# Meta Dictionary

The meta dictionary consists of definitions for DICT, PRINTER, and SYSENV application models in the Uniface Application Objects Repository. You can use the meta dictionary to generate reports of your application objects.

The Application Objects Repository is a normal data structure stored in a host DBMS, so all the facilities of the host DBMS can be used to work with that data. Definitions in the Repository can be exported, printed, cross-referenced, and so on, so any processing that a DBMS can do with data can be done with the data of the Repository. 

The source for objects defined in the Repository is held in the tables or files associated with the entities of the application models DICT, PRINTER, and SYSENV. Uniface supplies the definitions for these application models so that you can include them in your own Repository. These definitions are called the _meta dictionary_. 

You can use the meta dictionary definitions to provide:

  * Help information for your users that includes definitions from the Repository. 

  * Definition listings of your application objects in a format that exactly meets your needs. 

## Installing the Meta Dictionary

Although you can install the meta dictionary when you install Uniface, it is often more convenient to do this at another time. As long as the file umeta.xml remains in the installation directory, you can install the meta dictionary with this command line switch: 

     /ins meta

This command copies the definitions for the meta dictionary from the installation directory into your Application Objects Repository. 

## Repository Views

After you have installed the meta dictionary, your Application Objects Repository contains the definitions for the entities and relationships of the application models DICT, PRINTER, and SYSENV. 

You can use the Repository Viewer to view the definitions of the meta dictionary. The following Repository views are the most valuable: 

  * Entities

  * Relationships 

## Using the Meta Dictionary Definitions

Once you have installed the meta dictionary definitions in your Application Objects Repository, these entities can be painted on components. This allows you to develop your own reports showing the Repository information. 

![Caution icon](../images/caution_icon.jpg)Caution:

To protect the contents of the Application Objects Repository, every component which accesses entities of the Repository should have behavior Limited. 

A limited component cannot alter the contents of the Repository. This ensures that the information in the Repository cannot be accidentally changed. 

![Caution icon](../images/caution_icon.jpg)Caution:

If you choose to update the Application Objects Repository with your own components, you can easily corrupt your definitions so that they can no longer be used by the Uniface compiler. Uniface accepts no responsibility for the contents of the Application Objects Repository if you choose to update it with your own components. 

**Related Information**  

[Create Custom Repository Reports](CREATING_YOUR_OWN_REPOSITORY_REPORTS.md)

[Generate Repository Reports](GENERATING_REPOSITORY_VIEWS.md)