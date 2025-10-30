[📋 Table of Contents](../toc.md)

---

# Proc: Struct Functions

Struct functions enable you to get information about a Struct (such as the number of members it has), get or set Struct annotations, or perform actions such as inserting and moving Strut members. Syntactically, they are treated as Struct members and are accessed using the de-reference operator (->). However, they are not part of the Struct member list and they do not have an index.

## Syntax

Struct->StructFunction

## Context

  * Structa variable or parameter of type struct or any that references a Struct. If Struct does not refer to a Struct, it returns error -84 in $procerror.

  * StructFunctionpredefined pseudo-member of a Struct; the function name always begins with a dollar sign $. Unlike other functions, they do not use parentheses ().

## Errors

Table 1. Values of $procerror Commonly Returned Following Struct Functions Value  |  Error Constant |  Meaning   
---|---|---  
-84 |  UACTERR_NO_OBJECT |  StructVariable refers to zero Structs  
-1151 |  USTRUCTERR_NO_COMMON_CHARACTERISTICS |  Collection of Structs that do not share a common parent or the specified characteristic  
-1157 |  USTRUCTERR_ILLEGAL_MEMBER_TYPE |  Not a valid Struct member type  
  
**Subtopics**

  * [$collSize](collsize.md)  
Get the number of Struct nodes in the collection.
  * [$dbgString](dbgstring.md)  
Get a string that represents the Struct or Struct collection, including annotations.
  * [$dbgStringPlain](dbgStringPlain.md)  
Get a string that represents the Struct or Struct collection, without the annotations ($tags).
  * [$index](index.md)  
Get or set the index (position) of a node in a Struct collection.
  * [$isLeaf](isleaf.md)  
Checks whether a Struct member is an end point of the Struct tree.
  * [$isScalar](isscalar.md)  
Checks whether a Struct node is a scalar Struct.
  * [$istags](istags.md)  
Checks whether the Struct is a $tags Struct containing annotations.
  * [$memberCount](membercount.md)  
Get the number of members in a Struct.
  * [$name](name.md)  
Get or set the name of a Struct member, as it is known to its parent.
  * [$parent](parent.md)  
Get or set the parent of the Struct node.
  * [$scalar](scalar.md)  
Retrieve a collection of all scalar members of a Struct, or assign a scalar value to a Struct.
  * [$tags](tags.md)  
Get or set annotations for a Struct.

**Related Information**  

[Struct Functions](StructFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Struct members.")

[Struct Access Operators](StructAccessOperators.md "You can address collections of Structs by name and individual Structs by name and index using the Struct access operatorsthe de-reference operator \(->\) and the index operator \({N}\).")

Structs