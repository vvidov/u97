[📋 Table of Contents](../toc.md)

---

# Generating Referential Integrity Scripts

## Before You Begin

It is recommended that you analyze your application model before creating your SQL scripts.

  1. Choose Utilities ► Deployment ► SQL Integrity and select the database.

  2. Select the the appropriate application model. (Choose File ► Open Model if required). 

  3. In the Create Script form, select the types of script files you want to create and provide the appropriate file names.

One script will be created for each option you select.

  4. To view the relationships on which the SQL scripts will be based, click Browse.

This displays the Display Relationship Referential Integrity Overview form.

  5. Click Create to generate the script files. Uniface does the following:

     * Reads the entity descriptors stored in ULANA and USYSANA.

     * Creates the script file or files with the names specified in the File Name field. The generated files are written to the current directory, or to the directory assigned in the assignment file.

**Related Information**  

Descriptors

Generating Referential Integrity Scripts