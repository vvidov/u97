[📋 Table of Contents](../toc.md)

---

# Map Files 

A map file is an ASCII file containing instructions that describe how data is copied from existing entity and field definitions to new model definitions.

Changes to field and entity definitions in the application model can change the physical structure of the underlying database tables or files. To avoid data loss, you can use map files to convert data copied from existing definitions to match the new model definitions. A map file allows you to specify exactly how data in each source entity is copied to the target entity. 

Use map files when you need to:

  * Add fields to an existing entity or change the lengths of fields

  * Split an existing entity into several entities

  * Selectively copy parts of an existing entity to another entity

You can create map files using the Map File Utility. Alternatively, you can use a text editor and define the syntax yourself. 

Use a map file to control the copying of data from source to target entities using the Convert Data Utility utility in the Uniface Development Environment, the /cpy command line switch, or the entitycopy and $ude Proc commands.

![Note icon](../images/note_icon.gif)Note: If you do not use a map file when copying data, the definitions of target entities are taken from the data export file, not from the database definitions in the target database.

## Map File Contents

A map file is organized into sections, with each section representing one entity mapping. Each section contains:

  * Map headerindicates the start of a group of mapping instructions:

#map

The map header is optional if there is only one section in the map file.

  * Entity mapping instructionspecifies the source and target entities. The syntax is as follows:
        
        TargetEntity.Model {=} SourceEntity.Model

The target and source entities can be separated by an equals sign (=), spaces, or tabs.

![Note icon](../images/note_icon.gif)Note: You can also specify "* = *" to map all source entities to their corresponding target entities.

  * Optionally, a _Copy corresponding_ instructiona line containing an asterisk (*). 

This indicates that for each pair of fields in the source and target entities that have the same field name, the contents of the source field should be copied to the target field.

All fields in the target entity that are not mapped by a copy corresponding instruction are made empty.

  * Zero or more field mapping instructionseach field mapping specifies a source and target field. The syntax is as follows:
        
        TargetField {=} SourceField {[{Test,}{MapChars}]}

Use unqualified field names (that is, without the associated entity name appended) for the sources and target fields. The target and source fields can be separated by an equals sign (=), spaces, or tabs. The optional extraction parameters Test and MapChars are described in the tables.

Table 1. Test Parameter for Field MappingsForm of Test | Meaning  
---|---  
(omitted)  | Use MapChars to map the characters from SourceField to TargetField.  
=x  | If the first character in SourceField matches x, use MapChars to map the data to TargetField. If the first character does not match x, no data is copied.  
!x  | If the first character in SourceField does not match x, use MapChars to map the data to TargetField. If the first character matches x, no data is copied.  
?x  | If the first character in SourceField matches x, use MapChars to map the data to TargetField. If the first character does not match x, copy the entire field to TargetField.  
  
Table 2. MapChars Parameter for Field MappingForm of MapChars | Meaning  
---|---  
(omitted)  | Copy all data from SourceField to TargetField.  
n | Skip n characters before copying.  
{n}, m | Skip n characters, then copy m characters. If n is omitted, copy the first m characters.  
{n,}<x | Skip n characters, then copy up to, but not including, the next character x that occurs in SourceField. If x is not found, TargetField is filled with the remaining characters.  
{n,}>x | Beginning after the first character x that occurs in SourceField, skip n characters, then copy the remaining characters in SourceField to TargetField. If x is not found, TargetField is empty.  
  
A section is terminated by a blank line, another map header or the end of the map file. This means that, while you can use blank lines between the sections of a map file, you may not include blank lines within a section.

On each line of the file, any characters following a semicolon (;) are treated as comments. This means that a line may contain only a comment or it can have a map instruction followed by a comment.

## Restrictions

The following restrictions apply to mapping instructions:

  * The field data type defined in the application model for the source and target fields must be the same. If they are not, the results are unpredictable.

  * Syntactic and semantic checks are _not_ performed as the data is copied.

  * Included entities can be mapped only when there is a single occurrence of the included entity.

  * The Test and MapChars parameters are based on the physical contents of the data in the field. This means that you should use these parameters only with seven-bit character fields (that is, Uniface Font 0)

![Caution icon](../images/caution_icon.jpg)Caution:

Uniface does not check for these restrictions. They are your responsibility.

Table 3. Field Mapping InstructionsField mapping instruction | Contents of IN | Contents of OUT  
---|---|---  
OUT=IN  | ABCDEFGHIJ | ABCDEFGHIJ  
OUT=IN[3]  |  | DEFGHIJ  
OUT=IN[,4]  |  | ABCD  
OUT=IN[3,4]  |  | DEFG  
OUT=IN[<F] |  | ABCDE  
OUT=IN[3,<F] |  | DE  
OUT=IN[>C] |  | DEFGHIJ  
OUT=IN[3,>F] |  | J  
OUT=IN[=A] | ABCDEFGHIJABCD | ABCDEFGHIJ  
OUT=IN[=a] |  | (null)  
OUT=IN[=A,3] |  | DEFGHIJ  
OUT=IN[!A] | ABCDEFGHIJ | (null)  
OUT=IN[!a] |  | ABCDEFGHIJ  
OUT=IN[!a,4] |  | ABCD  
OUT=IN[?A] | ABCDEFGHIJ | ABCDEFGHIJ  
OUT=IN[?A,<F] |  | ABCDE  
OUT=IN[?A,>J] |  | (null)  
OUT=IN[?a] |  | ABCDEFGHIJ  

**Related Information**  

[Defining Map Files](DEFINING_MAP_FILES.md "To create and edit map files you can use the Map File Utility.")

[Using Map Files](usingMapFiles.md "Typical situations for using map files occur when you need to restructure an entity by adding or removing fields, changing definitions, and so on.")

[Map File Utility](Map_File_utility.md "The Map File Utility enables you to define map files for use in converting data copied from one entity to another.")

[Convert Data Utility](Convert_Data_utility.md "The Convert Data Utility enables you to convert data between all supported DBMS formats as well as converting to and from Uniface export files.")

[/cpy](cpy.md "Copy data from one DBMS to another.")

[entitycopy](entitycopy.md "Copy data from one DBMS or file to another.")

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")