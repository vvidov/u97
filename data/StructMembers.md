[📋 Table of Contents](../toc.md)

---

# Structs and Members

A Struct is a data structure in memory, consisting of one top node and zero or more sub-nodes called members. Each member can hold a scalar data value (such as a number, string, or date), or it can hold another (nested) Struct. 

For example, a book is a complex data structure that can be represented by a Struct. 

Figure 1. Struct for a Book  
![Simple Struct representing a book](../images/BookStruct.png)

This illustrates a number of characteristics of Structs:

  * A Struct consists of a top-level node and an arbitrary number of sub-nodes, known as members. 

For example, the Book Struct contains members called Title, Preface, and Chapter. 

  * A Struct member can have a value. This can be: 

    * A scalar value, such as numeric, float, string, boolean, date, or time. For example, the value of first Title member is the string "Getting Started". 

A Struct member that has no value, or only a single scalar value, is a Struct leaf. 

    * A Struct, in which case it is a nested Struct. For example, each Chapter is a nested Struct because it has child members. 

  * A Struct can hold a mixture of both scalar members and nested Struct members. 

For example, the Book Struct contains two scalar members (Title and Preface) and two nested Structs (Chapter).

  * A Struct or Struct member can have a name. 

If it has a name, the name is case-sensitive. If it is a nested Struct, it is known to its parent by its name. The name can consist of an empty string (""), so an expression such as vStruct->"" refers to all members that have an empty string as a name.

  * Members of a Struct can have the _same_ name. 

For example, there are multiple members called Chapter and Section. Thus, if a struct variable references a Struct by name (for example vBook->Chapter), it contains a collection of references to all Structs with that name. For more information, see [Struct Dereference Operator (->)](structDereferenceOperator.md "Access the members of a Struct by name.").

  * Struct members are sequentially ordered.

They can be addressed by their index position, making it possible to address a specific member, even if it has the same name as another member, or no name. For example, vBook->Chapter{2} refers to the second chapter member. For more information, see [Struct Index Operator ({N})](structIndexOperator.md "Access a member of a Struct by its index position in the Struct.").

  * A Struct or nested Struct node can have a special $tags Struct containing annotations. This Struct is not counted as a normal member of the Struct. In the example, $tags is available (but not shown) on the Book Struct, and on the Chapter Structs. For more information, see [Struct Annotations](structAnnotations.md "Struct annotations are descriptive data elements \(also known as tags\) that are used to correctly interpret data in Struts and convert data to and from Uniface component data, XML, and JSON.")..

![Note icon](../images/note_icon.gif)Note: The term Struct node is often used for the top-level Struct and nested Structs, to distinguish them from scalar Struct members. The term refers to the Struct, excluding child nodes but including its properties, such as name and $tags. 

Most importantly, Structs are dynamic. You can add members to Structs, copy or move members from one Struct to another, and change the values of Struct members. For more information, see [Working with Structs](ManipulatingStructs.md "The following topics explain how you can create, update, manipulate, and delete Structs.").

When working with Structs for XML or XHTML, you may need to add members to Struct leaves, in which case they implicitly become nested Structs with mixed content, or remove members from a nested Structs to make them Struct leaves.For more information, see [Struct Leaves](structLeaves.md "A Struct leaf is a Struct member that has no value, or only a single scalar value. However, adding another value \(member\) to a Struct leaf implicitly changes it to a nested Struct. The value of the former leaf is now held in a nameless Struct, known as a scalar Struct, and the nested Struct has a mixed data structure that may require special handling.").

**Related Information**  

[struct](DataTypeStruct.md "Uniface data type containing an ordered collection of references to one or more Struct nodes.")

[Transforming Complex Data Using Structs](HandlingComplexDynamicData.md "You can dynamically transform complex data structures, such as XML, JSON, or Uniface component structures, into another format using in-memory data structures called Structs.")