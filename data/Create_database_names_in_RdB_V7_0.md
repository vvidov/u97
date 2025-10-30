[📋 Table of Contents](../toc.md)

---

# Create Database Names in Rdb V7.0

  1. Start interactive SQL and create a database. The following example creates the database called example in your current directory:
         
         sql> create database filename example;
         sql> exit;

  2. Create (or edit) the assignment file so that you can log on to the database you created when you run Uniface. For example, for the database example, you will need to add the following line to the assignment file:
         
         $RDB RDB:example||

  3. Use the SQL files supplied in the installation kit to create Uniface tables, indexes and, if specified, modules in the database.

  4. Run the installation procedure, assigning the $UUU path to the Rdb path, and then installing UOBJ.