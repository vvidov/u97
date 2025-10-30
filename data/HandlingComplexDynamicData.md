[📋 Table of Contents](../toc.md)

---

# Transforming Complex Data Using Structs

You can dynamically transform complex data structures, such as XML, JSON, or Uniface component structures, into another format using in-memory data structures called Structs. 

The ability to transform complex data from one format to another is a common requirement. For example, web services often use and produce XML that does not directly correspond to Uniface data structures such as entities and lists. For Uniface applications to consume or produce complex data, it needs to be converted to or from Uniface entities, lists, or XML streams. 

By creating and manipulating Structs, you can:

  * Convert XML or JSON data received from web services into data structures that Uniface can handle, such as a component data structure

  * Convert the data in a Uniface component into a nested XML or JSON data structure

  * Merge data from different components for use in another component

  * Extract desired information from any type of complex data structure

## Data Type struct

The struct data type is used for complex data that is typically represented as a tree, with nodes (sub-trees or branches) and leaves (data values). It is intended for data manipulation rather than storing data, so it is available only for variables (local, component, global, and general) and parameters, but not for fields. 

Assigning a value to a variable or parameter of type struct, implicitly creates a tree-like data structure in memory known as a Struct. It has a single top node, and one or more sub-nodes called members. Each member can hold a scalar data value (such as a string, date, or numeric) or it can be another Struct. 

![Note icon](../images/note_icon.gif)Note: The term Struct (capitalized) is used generically for data objects of type struct, whether they are a top nodes or members. The term struct (lowercase, monospace font) is used for the Proc data type. 

This distinction is important because a struct variable or parameter does not actually hold data. Instead, it holds an ordered collection of references to one or more Structs. This means that several variables can refer to the same Struct, and a change made through one of these variables is reflected in the other variables that refer to the same Struct. In this respect the struct type is like the handle type. It is very different from scalar value types such as stringif you have two string variables with the same values, changing the value of one does not affect the value of the other. 

Uniface provides specialized operators, functions, and Proc instructions that enable you to manipulate data in a Struct. The following topics provide more information on Structs and how you can manipulate them in Proc to transform complex data into other formats.

**Subtopics**

  * [Complex Data Structures](complexStructureData.md)  
Complex data usually features one or more levels of nested data and is often represented as a tree-like structure. Uniface component structures, XML data, and JSON strings are typical examples of complex data structures.
  * Structs for Uniface Component Data  
You can use the Proc instructions componentToStruct and structToComponent to convert complex data from and to Uniface components.
  * Structs for XML Data  
You can use the Proc instructions xmlToStruct and structToXml to convert complex data from and to XML.
  * Structs for JSON Data  
You can use the jsonToStruct and structToJson Proc statements to convert complex data from and to JSON.
  * Example: Struct Conversions  
This example uses Struct manipulation to transform incoming XML data into Uniface entities so that the data can be updated, and transform it back to original XML format. 

**Related Information**  

Structs

[struct](DataTypeStruct.md "Uniface data type containing an ordered collection of references to one or more Struct nodes.")

XML Constructs