[📋 Table of Contents](../toc.md)

---

# Example: Identical Member Names

This example demonstrates that a Struct may contain multiple members with the same name. 

This makes it possible for it to reflect XML documents, which allow multiple elements with the same name. 

     entry IDENTICAL_MEMBER_NAMES
    variables
      struct vStruct
      numeric I
    endvariables
    
      call printHeader("IDENTICAL_MEMBER_NAMES") ; display entry header in the message frame
    
      ; Build a Struct with 3 members named 'a'
      vStruct->a = "A1"
      vStruct->a{2} = "A2"    ![Reference to callout number 1](../images/zzCallout1.png)
      vStruct->a{-1} = "A3"   ![Reference to callout number 2](../images/zzCallout2.png)
    
      ; vStruct->a returns a collection of 3 references:
      putmess "$collSize of vStruct->a is %%(vStruct->a->$collSize)%%%" ![Reference to callout number 3](../images/zzCallout3.png)
      putmess vStruct->$dbgstring
    
    end ;- entry IDENTICAL_MEMBER_NAMES

![Callout number 1](../images/zzCallout1.png)|  When assigning a value to a Struct member, specifying an index number adds or updates the member at that position in the Struct.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  Specifying an index number of -1 adds a member to the end of the Struct.   
![Callout number 3](../images/zzCallout3.png)|  The $collsize Struct function returns the number of members in the Struct, or in this case, the collection of Struct members named a.

     ===============================
           IDENTICAL_MEMBER_NAMES
    ===============================
    $collSize of vStruct->a is 3
    []
      [a] = "A1"
      [a] = "A2"
      [a] = "A3"  
  
For more information on dealing with collections, see the example STRUCT_COLLECTIONS().

**Related Information**  

[$collSize](collsize.md "Get the number of Struct nodes in the collection.")