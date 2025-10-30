[📋 Table of Contents](../toc.md)

---

# Create Table Utility

The Create Table utility generates SQL command scripts needed to build the database tables required for the application data. 

The command file contains all the Data Definition Language (DDL) instructions for the chosen DBMS. These are based on definitions in the application model. You can edit the command file, before running it with any text editor.

![Note icon](../images/note_icon.gif)Note: Uniface can create tables, indexes and relationship definitions 'on the fly' at run time for systems that allow this without DBA authority. That is, Uniface creates a new table whenever an attempt is made to access a nonexistent table. However, this does not guarantee that all definitions are created.

**Subtopics**

  * Creating Tables in a Supported DBMS  
After you have defined and analyzed a Uniface application model, you can store your entity definitions in a data dictionary of any DBMS supported by Uniface.
  * [Create Table Restrictions](CREATE_TABLE_RESTRICTIONS.md)  

**Related Information**  

Creating Tables in a Supported DBMS

[Create Table Restrictions](CREATE_TABLE_RESTRICTIONS.md)