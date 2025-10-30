[📋 Table of Contents](../toc.md)

---

# Defining Field Interface Templates

A field interface template is a named collection of values for a field interface, which defines the physical storage format of the field in the database.

  1. From the Editors menu, choose Templates ► Field Interface.

  2. Enter a Template Name and optional Description.

  3. Select the Uniface Data Type for which this template can be used.

Uniface populates the Data Packing fields with the default packing code associated with the field.

  4. If necessary, you can select another Data Packing from the drop-down list, or enter a packing code in the preceding edit box.

  5. In Fixed Length of Field, specify the physical length of the field in the database in characters.

If you do not provide a value, Uniface uses the default length for the data type, for example 40 for String, C packing code.

The complete shorthand code is displayed in the Shorthand field.

  6. If the template is to be used for a field interface that includes subfields, variable length fields, or database I/O translation, click More to define additional field interface properties. 

Normally, you do not need to consider these properties. They are intended only for existing databases which support these features. 

  7. Choose File ► Save to save the definition, or click OK to save the template and exit the editor.

For example, if you want to define a packing code with decimals, such as F8.2 or C8.2, enter `F2` in the Data Packing edit field and `8` in the Fixed Length of Field.

**Related Information**  

Field Interface Definitions