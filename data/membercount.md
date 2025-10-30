[📋 Table of Contents](../toc.md)

---

# $memberCount

Get the number of members in a Struct.

StructVariable->$memberCount

## Return Values

The value returned by $memberCount depends on whether StructVariable refers to a single Struct or to multiple Structs.

Table 1. Return Values  Return Value  |  Meaning   
---|---  
0 |  Struct has no members   
>=0 |  Number of members in the Struct.   
1 |  Struct has 1 member, or Struct has 1 member and 1 scalar member that holds the value of the Struct itself (only applicable for mixed content).  
-1 |  StructVariable refers to a collection of Structs, or is not a Struct  
  
Table 2. Values of $procerror Commonly Returned Following Struct Functions Value  |  Error Constant |  Meaning   
---|---|---  
-84 |  UACTERR_NO_OBJECT |  StructVariable refers to zero Structs  
-1151 |  USTRUCTERR_NO_COMMON_CHARACTERISTICS |  Collection of Structs that do not share a common parent or the specified characteristic  
-1157 |  USTRUCTERR_ILLEGAL_MEMBER_TYPE |  Not a valid Struct member type  
  
## Description

The $memberCount function is intended for use with a struct variable or parameter that refers to a single Struct. 

The value returned by $memberCount does not include annotations; these can be accessed using $tags. 

If Struct refers to more than one Struct, you can use the $collSize function to get the number of Structs in the collection.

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

[$collSize](collsize.md "Get the number of Struct nodes in the collection.")

$tags