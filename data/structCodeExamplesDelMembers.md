[📋 Table of Contents](../toc.md)

---

# Example: Removing Members

This example demonstrates how Struct members can be removed (detached) from their parent. 

![Note icon](../images/note_icon.gif)Note: Members are _deleted_ only when there are no more references to the Struct.

     entry REMOVE_MEMBER
    variables
      struct vStruct
    endvariables
    
      call printHeader("REMOVE_MEMBER") ; display entry header in the message frame
    
      ; Build a Struct with two members
      vStruct->a = "AAA"
      vStruct->b = "BBB"
      putmess vStruct->$dbgstring ![Reference to callout number 1](../images/zzCallout1.png)
    
      ; Detach b from its parent:
      vStruct->b->$parent = "" ![Reference to callout number 2](../images/zzCallout2.png)
      putmess "Member 'b' has been removed:"      
      putmess vStruct->$dbgstring
    
    end ; entry REMOVE_MEMBER

![Callout number 1](../images/zzCallout1.png)|  Display the Struct in the message frame:

     []
      [a] = "AAA"
      [b] = "BBB"  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Remove Struct b by assigning an empty string to its parent. The resulting Struct has only one member:

     Member 'b' has been removed:
    []
      [a] = "AAA"  

**Related Information**  

[$parent](parent.md "Get or set the parent of the Struct node.")