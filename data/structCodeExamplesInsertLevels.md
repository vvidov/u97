[📋 Table of Contents](../toc.md)

---

# Example: Inserting Levels in a Struct

This example shows how to insert an additional level into a Struct.

By way of contrast, see Example: Removing Levels from a Struct.

     entry INSERT_STRUCT_LEVEL
    variables
      struct vStruct, vNewLevel
    endvariables
    
      call printHeader("INSERT_STRUCT_LEVEL") ; display entry header in the message frame
    
      ; Build a Struct ![Reference to callout number 1](../images/zzCallout1.png)
      vStruct->levelA = $newstruct
      vStruct->levelA->childX = "xx"
      vStruct->levelA->childY = "yy"
      vStruct->levelA->childComplex = $newstruct
      vStruct->levelA->childComplex->childZ = "zz"
    
      putmess "Original Struct:"
      putmess vStruct->$dbgstring
    
      ; Insert a new Struct level between 'vStruct1->levelA'
      ; and its children
      vNewLevel = $newstruct
      vStruct->levelA->*->$parent = vNewLevel ![Reference to callout number 2](../images/zzCallout2.png)
      vStruct->levelA->levelB = vNewLevel ![Reference to callout number 3](../images/zzCallout3.png)
    
      putmess "Struct with new LevelB" ![Reference to callout number 4](../images/zzCallout4.png)
      putmess vStruct->$dbgstring
    
    end ;- entry INSERT_STRUCT_LEVEL

![Callout number 1](../images/zzCallout1.png)|  The initial Struct looks like this:

     Original Struct:
    []
      [levelA]
        [childX] = "xx"
        [childY] = "yy"
        [childComplex]
          [childZ] = "zz"  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Create a Struct and change the parent of LevelA's children to the new Struct.  
![Callout number 3](../images/zzCallout3.png)|  Add a member to LevelA called LevelB, and assign it the new Struct.  
![Callout number 4](../images/zzCallout4.png)|  The resulting Struct looks like this:

     Struct with new LevelB
    []
      [levelA]
        [levelB]
          [childX] = "xx"
          [childY] = "yy"
          [childComplex]
            [childZ] = "zz"