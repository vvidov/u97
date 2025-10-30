[📋 Table of Contents](../toc.md)

---

# Generate and Maintain Cross-Reference Data

Cross-reference data is maintained in the UXCROSS repository table. Once the UXCROSS table exists, you can use the Cross Reference utility to import information from symbol table files in the working directory or delete cross-reference records from the table.

To generate and maintain cross-reference data:

  1. Create the UXCROSS repository table by compiling one or more objects with the command line switch [/sym](sym.md "Specify whether object references are generated during compilation, and where they are located.")=2 or 3. 

  2. Optionally, set the [$SYMBOL_TABLE](SYMBOLTABLE.md "Specifies whether symbol tables files and cross-reference data are generated during compilation.") in idf.asn to determine the automatic behavior during compilation.

Value | Meaning  
---|---  
0 | Do not store object references during compilation  
1 | Store object references in symbol table files in the working directory  
2 | Generate cross-reference data to the UXCROSS repository table from internal object references  
3 | Store object references to symbol table files and generate cross-reference data in the UXCROSS repository table  
  
  3. In the Development Environment, choose Go To ► Administration ► Cross Reference.

  4. In the Edit Cross Reference dialog, enter a profile for the objects for which you want import or delete cross-reference data.

  5. Click the appropriate option to ensure that cross-reference data is available only for development object definitions in the Repository. 

  6. Click Import to import object references from symbol tables into the UXCROSS repository table, or click Delete to delete data from this table.

  7. Click View to go to the Cross-Reference Repository Report to view the data.

**Related Information**  

[Cross-Reference Data and Facilities](CROSS_REFERENCE_DATA.md "Cross-reference data identifies where objects are used or referenced in application sources. For example, it can identify all the components that use a specific entity, and where and how the entity is referenced \(in component structure, or at a particular line in a trigger\). Uniface provides facilities for generating, maintaining, reporting, and using this cross-reference information.")