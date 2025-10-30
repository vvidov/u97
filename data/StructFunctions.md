[📋 Table of Contents](../toc.md)

---

# Struct Functions

Struct functions enable you to get information about a Struct (such as the number of members it has), get or set Struct annotations, or perform actions such as inserting and moving Struct members. 

Syntactically, they are treated as Struct members and are accessed using the dereference operator (->): 

Struct->StructFunction

For example:

    vBook->$membercount

Unlike true members, Struct functions are not part of the Struct member list and they do not have an index.

Struct function names always begin with a dollar sign $. Unlike other functions, they do not use parentheses ().

Table 1. Struct Functions  Proc  |  Description   
---|---  
[$collSize](collsize.md "Get the number of Struct nodes in the collection.") | Get the number of Structs in the collection  
[$dbgString](dbgstring.md "Get a string that represents the Struct or Struct collection, including annotations.") | Get a string that represents the Struct or Struct collection.   
[$dbgStringPlain](dbgStringPlain.md "Get a string that represents the Struct or Struct collection, without the annotations \($tags\).") | Get a string that represents the Struct or Struct collection, but without annotations.   
[$index](index.md "Get or set the index \(position\) of a node in a Struct collection.") | Get or set the index of the Struct in a Struct collection.  
[$isLeaf](isleaf.md "Checks whether a Struct member is an end point of the Struct tree.") | Check whether a Struct is a Struct leaf (the logical end point in a Struct tree)  
[$isScalar](isscalar.md "Checks whether a Struct node is a scalar Struct.") | Check whether a Struct is a scalar Struct.  
[$istags](istags.md "Checks whether the Struct is a $tags Struct containing annotations.") | Check whether the Struct is a $tags Struct for another Struct   
[$memberCount](membercount.md "Get the number of members in a Struct.") | Get the number of members in a Struct.   
[$name](name.md "Get or set the name of a Struct member, as it is known to its parent.") | Get the name of a Struct  
[$parent](parent.md "Get or set the parent of the Struct node.") | Get or set the parent of the Struct.   
[$scalar](scalar.md "Retrieve a collection of all scalar members of a Struct, or assign a scalar value to a Struct.") | Get or set the scalar members of a Struct  
[$tags](tags.md "Get or set annotations for a Struct.") | Get or set annotations for a Struct.   
  
## Setting Struct Functions

Although most Struct functions only return information, the $index, $parent, and $tag functions can be used to change data. You can use: 

  * $index to insert a member into a Struct at the specified index.

  * $parent to move a Struct member from one Struct to another.

  * $tags to set the value of annotations, or define your own annotations fro use in conversion routines.

For more information, see [Struct Annotations](structAnnotations.md "Struct annotations are descriptive data elements \(also known as tags\) that are used to correctly interpret data in Struts and convert data to and from Uniface component data, XML, and JSON.").

**Related Information**  

Proc: Struct Functions