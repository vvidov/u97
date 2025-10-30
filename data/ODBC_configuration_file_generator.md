[📋 Table of Contents](../toc.md)

---

# Uniface ODBC Configuration File Generator

The Uniface ODBC Configuration File Generator helps you configure the assignment file with the specific settings appropriate for your data source. 

The displayed output of the form is a fragment of the assignment file containing the connector settings, and a block of data types appropriate for the data source. You can save the fragment assignment file and the data types file.

## Buttons

  * Select Data Sourcebrowse for a data source.

  * Wrap linesmakes the displayed driver settings more readable.

  * Save Assave the displayed fragment to disk. Modify these settings as necessary. Include these settings in your assignment file before opening the DBMS via ODBC.

  * Save Assave the displayed data types to disk as an ODBC .cfg file. You can modify these data type mappings as necessary.

## Fields

  * Data Sourcedisplays the DSN (Data Source Name) and Driver name of your chosen data source

  * Driver Settingsdisplays the assignment file fragment. 

When you have selected a data source, the utility detects the connector settings for the data source.

  * Data typesdisplays the data types supported by the connector

The utility detects the data types available for the data source you selected above and displays them.

## How to

Configuring ODBC

**Related Information**  

[data types](data_types_ODBC.md "Specify the file containing the data type specification.")