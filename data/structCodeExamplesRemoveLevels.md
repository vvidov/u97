[📋 Table of Contents](../toc.md)

---

# Example: Removing Levels from a Struct

This example demonstrates how to remove a level from a Struct.

By way of contrast, see [Example: Inserting Levels in a Struct](structCodeExamplesInsertLevels.md "This example shows how to insert an additional level into a Struct.")

     entry REMOVE_STRUCT_LEVEL
    ; This entry shows how to remove a level from a Struct
    ; (the reverse of the INSERT_STRUCT_LEVEL)
    variables
      struct vStruct
    endvariables
    
      call printHeader("REMOVE_STRUCT_LEVEL") ; display entry header in the message frame
    
      ; Build a struct ![Reference to callout number 1](../images/zzCallout1.png)
      vStruct->levelA = $newstruct
      vStruct->levelA->levelB = $newstruct
      vStruct->levelA->levelB->childX = "xx"
      vStruct->levelA->levelB->childY = "yy"
      vStruct->levelA->levelB->childComplex = $newstruct
      vStruct->levelA->levelB->childComplex->childZ = "zz"
    
      putmess vStruct->$dbgstring
    
      ; Remove level B, so that all its children become children of levelA.
      vStruct->levelA->levelB->*->$parent = vStruct->levelA ![Reference to callout number 2](../images/zzCallout2.png)
      vStruct->levelA->levelB->$parent = "" ![Reference to callout number 3](../images/zzCallout3.png)
      putmess vStruct1->$dbgstring
      
    end ;- entry REMOVE_STRUCT_LEVEL

![Callout number 1](../images/zzCallout1.png)|  The initial Struct looks like this:

     []
      [levelA]
        [levelB]
          [childX] = "xx"
          [childY] = "yy"
          [childComplex]
            [childZ] = "zz"  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Assign vStruct1->levelA as parent of levelB's children.   
![Callout number 3](../images/zzCallout3.png)|  Reset the parent of vStruct1->levelA->levelB to an empty string.  ![Note icon](../images/note_icon.gif)Note:  LevelB is no longer part of a containing Struct, and no struct variables refer to levelB, so the Struct is deleted, that is, it is removed from memory.   
![Callout number 4](../images/zzCallout4.png)|  The Struct now looks like this:

     []
      [levelA]
        [childX] = "xx"
        [childY] = "yy"
        [childComplex]
          [childZ] = "zz"