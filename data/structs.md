[📋 Table of Contents](../toc.md)

---

# Structs

A Struct is a tree-like data structure in memory that is used to dynamically manipulate complex data and transform it from or to XML or Uniface component data. Variables of type struct are used to access the Struct. Proc commands, access operators, and information functions enable you create, build, and manipulate the Struct. 

## Structs

A Struct is a collection of data objects, or nodes, that are hierarchically organized under a single root node.

Figure 1. Simple Struct  
![simple struct](../images/SimpleStruct.png)

A node that has a parent node is a Struct member. A member can be a Struct itself, in which case it is called a nested Struct. 

## Struct Variables

A Struct exists only in memory, and it exists only as long as there is a struct variable or parameter that refers to it (or one of its members). A struct variable does not contain the value. Instead, it contains zero or more _references_ to Struct nodes. 

One struct variable can contain multiple references to different Struct nodes, and several variables can refer to one Struct node. 

Figure 2. Struct Variables  
![One Struct variable references multiple nodes, and multiple variables reference the same node.](../images/StructAndVar1.png)

For more information, see Struct Variables.

## Creating and Deleting Structs

A Struct can be explicitly created using the $newstruct Proc function (vStruct = $newstruct), or it can be implicitly created in the following ways: 

  * Assigning a value to a struct variable or parameter. 

  * Assigning a value to an allowed Struct function ($name, $parent, or $scalar) or to $tags. 
        
        vStruct->$name = "My Book"

![Note icon](../images/note_icon.gif)Note: Struct access operators, such as the de-reference operator (->) and the index operator ({N}), enable you to address Structs and their members by name and index number. Struct functions enable you to get and set the values and properties of Structs and their members, and insert, copy, move, and remove them. For more information, see [Struct Access Operators](StructAccessOperators.md "You can address collections of Structs by name and individual Structs by name and index using the Struct access operatorsthe de-reference operator \(->\) and the index operator \({N}\).") and [Struct Functions](StructFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Struct members.").

  * A Proc conversion instruction, such as xmlToStruct or componentToStruct is used. For example:
        
        xmlToStruct vStruct, "Book.xml" 

For more information, see [Proc for Manipulating Structs](procForStructs.md "The Proc language provides a struct data type, Proc statements and functions, as well as access operators and Struct functions that enable you to manipulate data in a Struct and transform it into other data formats.").

A Struct exists in memory as long as there is a struct variable or parameter that points to it. There is no Proc command to delete a Struct. Instead, a Struct is deleted as soon as it is no longer referenced by any struct variable or parameter, or it is no longer owned by another Struct. For example, reassigning the vStruct1 variable to another value deletes the Struct it refers to.

     vStruct1 = ""

Figure 3. Deleted Struct  
![Struct is deleted when it is no longer referenced by a Struct variable](../images/StructDeleted.png)

However, the Struct referenced by vStruct2 continues to exist.

For more information, see [Creating and Deleting Structs](creatingStructs.md "Structs are created using the $newstruct Proc function, but they can also be created implicitly. They are removed when there is no longer a parameter or variable that refers to them.") and [Assigning Values to Structs](assigningAndReferencingStructs.md "Structs are assigned to Structs either by reference or by value."). 

**Subtopics**

  * [Structs and Members](StructMembers.md)  
A Struct is a data structure in memory, consisting of one top node and zero or more sub-nodes called members. Each member can hold a scalar data value (such as a number, string, or date), or it can hold another (nested) Struct. 
  * Struct Variables  
A Struct variable is a variable (or parameter or non-database field) of type struct that holds an ordered collection of references to zero or more Structs or Struct members. 
  * [Struct Parameters](StructParameters.md)  
Structs can be passed as parameters by reference or by value. The default behavior is to pass Struct parameters by reference in partner operations and entries, and to pass them by value in public operations, but it is possible to override this behavior when declaring the parameters.
  * [Proc for Manipulating Structs](procForStructs.md)  
The Proc language provides a struct data type, Proc statements and functions, as well as access operators and Struct functions that enable you to manipulate data in a Struct and transform it into other data formats.
  * [Struct Access Operators](StructAccessOperators.md)  
You can address collections of Structs by name and individual Structs by name and index using the Struct access operatorsthe de-reference operator (->) and the index operator ({N}). 
  * [Struct Functions](StructFunctions.md)  
Struct functions enable you to get information about a Struct (such as the number of members it has), get or set Struct annotations, or perform actions such as inserting and moving Struct members. 
  * [Struct Annotations](structAnnotations.md)  
Struct annotations are descriptive data elements (also known as tags) that are used to correctly interpret data in Struts and convert data to and from Uniface component data, XML, and JSON. 
  * [Struct Leaves](structLeaves.md)  
A Struct leaf is a Struct member that has no value, or only a single scalar value. However, adding another value (member) to a Struct leaf implicitly changes it to a nested Struct. The value of the former leaf is now held in a nameless Struct, known as a scalar Struct, and the nested Struct has a mixed data structure that may require special handling.
  * [Working with Structs](ManipulatingStructs.md)  
The following topics explain how you can create, update, manipulate, and delete Structs.
  * Working With Structs: Code Examples  
To illustrate how Structs can be manipulated, you can inspect and execute the following Proc code examples.