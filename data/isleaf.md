[📋 Table of Contents](../toc.md)

---

# $isLeaf

Checks whether a Struct member is an end point of the Struct tree.

StructVariable->$isLeaf

## Return Values

Table 1. Return Values  Return Value  |  Meaning   
---|---  
0 |  StructVariable refers to nested Struct  
1 |  StructVariable refers to Struct leaf.  
  
Table 2. Values of $procerror Commonly Returned Following Struct Functions Value  |  Error Constant |  Meaning   
---|---|---  
-84 |  UACTERR_NO_OBJECT |  StructVariable refers to zero Structs  
-1151 |  USTRUCTERR_NO_COMMON_CHARACTERISTICS |  Collection of Structs that do not share a common parent or the specified characteristic  
-1157 |  USTRUCTERR_ILLEGAL_MEMBER_TYPE |  Not a valid Struct member type  
  
## Description

A leaf is the logical endpoint in a tree. All scalar Struct members are leaves in the Struct tree, but the reverse is not always true. For more information, see Struct Leaves.

If a Struct is a scalar Struct, or if it has a value and no sub nodes, it is a leaf and $isLeaf returns 1 (true). 

## Example: Check for Struct Nodes before Iterating

You can use $isLeaf to check whether a member is a nested Struct, before using $membercount. For example: 

    if (!vStruct->$isLeaf) ![Reference to callout number 1](../images/zzCallout1.png)
      i = 1
      while (i <= vStruct->$membercount) ![Reference to callout number 2](../images/zzCallout2.png)
        putmess "Member %%I have name %%(vStruct->*{i}->$name)" ![Reference to callout number 3](../images/zzCallout3.png)
        i = i + 1
      endwhile
    endif

![Callout number 1](../images/zzCallout1.png)|  If vStruct refers to the node of a nested Struct.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Get the number of members in the node.  
![Callout number 3](../images/zzCallout3.png)|  Put the name of each member in the message frame.  
  
Table 3. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

Struct Leaves