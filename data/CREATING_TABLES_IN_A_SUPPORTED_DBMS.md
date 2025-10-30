[📋 Table of Contents](../toc.md)

---

# Creating Tables in a Supported DBMS

After you have defined and analyzed a Uniface application model, you can store your entity definitions in a data dictionary of any DBMS supported by Uniface.

## Before You Begin

Ensure that you have analyzed your application models before you create tables for them.

To create tables, you need to first generate table creation scripts and then run them.

  1. Choose Utilities ► Deployment ► SQL Table and select a DBMS.

  2. Select the appropriate model.

  3. In the Create Table form, specify the tables you watn to create using the Add and Remove buttons. 

  4. Enter or a select a File Name for the command file and click Create.

Uniface does the following:

     * Reads the entity descriptors stored in ULANA and USYSANA. (These are created when you analyze your models.)

     * Creates a command file in the Data Definition Language (DDL) of the supported DBMS.

  5. To create tables, run the generated DDL command file using the DBMS.

For more information, see the connector documentation for your DBMS connector.

**Related Information**  

[Create Table Utility](Create_Table_utility.md "The Create Table utility generates SQL command scripts needed to build the database tables required for the application data.")

Database Connectors