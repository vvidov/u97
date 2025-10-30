[📋 Table of Contents](../toc.md)

---

# Copy and Adapt an Existing Translation Table

It is easier to adapt an existing table than to create a new one from scratch. An existing definition can match your particular device quite closely, if not exactly. 

The definitions for all the default translation tables that occur in USYS:usys.dol are not automatically available for your use. To modify one of these definitions, you must first load the source definitions for these tables in the Repository entity USOURCE.DICT. 

To copy and adapt an existing translation table:

  1. Import the Uniface table definitions, located in \misc\usource.xml, using the /cpy command line switch.
         
         /imp d:\uniface\misc\usource.xml

  2. Select the desired translation table in the USYS library, and and copy and paste it into your own library.

  3. Edit the Definition of the copied table.

For information on the syntax and mnemonics of translation tables, see Device Translation Table Syntax and Keyboard Translation Table Syntax.

Figure 1. Define Keyboard Translation Table form  
![Graphical content.](../images/DefineKTT.gif)

  4. Compile the table.

The compiled definitions are stored in the UOBJ.TEXT entity in the Repository. 

  5. Move the compiled definitions to a deployment archive using the Resources Manager (or to USYS:uobj.dol using the /dol command line switch). 

**Related Information**  

Translation Tables

Guidelines for Defining Keyboard Translation Tables