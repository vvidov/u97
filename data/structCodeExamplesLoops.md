[📋 Table of Contents](../toc.md)

---

# Example: Looping Over Structs

This example shows how to loop over a Struct to perform actions on the various levels.

The example calls two other entries: 

  * REMOVE_TAGS implements a simple loop that recursively removes the tags on a Struct and all its members and sub-members.

  * PRINT_STRUCT implements a slightly more complex loop that prints a representation of the Struct to the message frame that is similar to $dbgstring

     entry STRUCT_LOOPS
    variables
      struct vStruct
    endvariables
    
      call printHeader("STRUCT_LOOPS") ; display entry header in the message frame
    
      ; Create a Struct:
      vStruct->$name = "Demo Struct"
      vStruct->$tags->purpose = "sample"
      vStruct->description = "Sample Struct"
      vStruct->subNode = $newstruct
      vStruct->subNode->$tags->purpose = "sample too"
      vStruct->subNode->a = "AAA"
      vStruct->subNode->b = "BBB" 
      
     ; Print the Struct
      putmess "Print the whole Struct:"
      call PRINT_STRUCT(vStruct , "    ") ![Reference to callout number 1](../images/zzCallout1.png)
    
      ; Remove the tags from all levels of the Struct 
      call REMOVE_TAGS(vStruct)
      putmess "%%^After removing tags from the Struct:"
    
      ; Pass the Struct's collection of children for printing: ![Reference to callout number 2](../images/zzCallout2.png)
      putmess "%%^Print the collection of children of the Struct:"
      call PRINT_STRUCT(vStruct1->*, "    ")
    
    end ;- entry STRUCT_LOOPS

![Callout number 1](../images/zzCallout1.png)|  The newly-created Struct looks like this (as rendered by the PRINT_STRUCT entry):

     Print the whole Struct:
        [Demo Struct]
          [$tags]
            [purpose] = "sample"
          [description] = "Sample Struct"
          [subNode]
            [$tags]
              [purpose] = "sample too"
            [a] = "AAA"
            [b] = "BBB"  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  After calling REMOVE_TAGS to strip out the annotations, the PRINT_STRUCT entry shows that the annotations have been removed: 

     After removing tags from the Struct:
      Print a collection of the children of the Struct:
        [description] = "Sample Struct"
        [subNode]
          [a] = "AAA"
          [b] = "BBB"

## REMOVE_TAGS

This entry loops over a Struct collection, recursively stripping tags from the Struct and all its children. 

The Struct passed in is a single Struct with multiple members. The tags are removes from that Struct, but not from its children, so the entry calls itself recursively.

     entry REMOVE_TAGS
      params
      struct pStruct: in  ; A reference can refer to one or more Structs 
    endparams
    variables
      numeric I, N
    endvariables
    
      if (pStruct->$collSize > 1) ; Multiple Structs in the collection ![Reference to callout number 2](../images/zzCallout2.png)
        I = 1 
        N = pStruct->$collSize
        while (I <= N)
          ; Call this entry recursively for each Struct in the collection
          call REMOVE_TAGS(pStruct{i}) 
          I = I + 1
        endwhile
      elseif  (pStruct->$collSize = 1); Single Struct, so strip tags: 
        pStruct->$tags->*->$parent = ""  ![Reference to callout number 2](../images/zzCallout2.png)   
    
        ; Recursively call this entry for all children of the current Struct.
        ; This is a single call, passing all children to the next level:
        if (pStruct->$membercount > 0) call REMOVE_TAGS(pStruct->*) ![Reference to callout number 3](../images/zzCallout3.png)
     
     else ; Zero Structs, so do nothing
    
     endif
    
    end ;- entry REMOVE_TAGS

![Callout number 1](../images/zzCallout1.png)|  When a collection is passed in, the entry calls itself for each Struct in the collection.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  When a single Struct is passed in (or, more precisely, one collection with $collsize = 1), the tags are stripped from that Struct. The action is applied to individual Structs only.   
![Callout number 3](../images/zzCallout3.png)|  If the Struct has children ($membercount > 0), the entry calls itself for each member.  
  
## PRINT_STRUCT

The structure of this entry is similar to REMOVE_TAGS, but it prints a representation of the Struct to the message frame that is similar to $dbgstring

![Note icon](../images/note_icon.gif)Note:  $dbgstring is slightly richer in functionality and more efficient than this Proc implementation, but this example shows how you can write a custom Struct print routine. Whereas the output of $dbgstring may change over Uniface versions, a custom implementation enables you to determine a specific format yourself.

     entry PRINT_STRUCT
      #comment using a define for double quotes to improve readability:
      #define DQ %%"%%%
    
      if (pStruct->$collSize > 1) ; Multiple structs in the collection ![Reference to callout number 1](../images/zzCallout1.png)
        ; This routine calls itself for each individual Struct in the collection:
        I = 1
        N = pStruct->$collSize
        while (I <= N)
          ; Call this routine recursively for each Struct in the collection
          call PRINT_STRUCT(pStruct{i}, pMargin)
          I = I + 1
        endwhile
      else  ; Single struct, so start printing: ![Reference to callout number 2](../images/zzCallout2.png)
    
        ; Assume we want to print the Struct, similar to $dbgstring output:
        ; Start printing
            if (pStruct->$isTags) ![Reference to callout number 3](../images/zzCallout3.png)
              putmess $concat(pMargin, "[$tags]", pStruct)  ; Use label '$tags' 
            elseif (pStruct->$isLeaf) 
              if (pStruct->$isScalar) ![Reference to callout number 4](../images/zzCallout4.png)
                  ; Leaf is already printed on preceding level:
                  if (!pStruct->$parent->$isLeaf)
                    ; Scalar, so print: value
                    putmess $concat(pMargin, "<DQ>%%pStruct%%%<DQ>")
                  endif
              else
                ; Leaf, so print: [name] = value 
                putmess $concat(  %\
                    pMargin, "[", pStruct->$name, "] = <DQ>%%pStruct%%%<DQ>") ![Reference to callout number 5](../images/zzCallout5.png)
              endif
            else
              ; Complex Struct, so print: [name]
              putmess $concat(pMargin, "[", pStruct->$name, "]")
            endif
    
          ; Print tags, if applicable:
          if (pStruct->$tags->$memberCount > 0)
            call PRINT_STRUCT(pStruct->$tags, $concat(pMargin, "  ")) ![Reference to callout number 6](../images/zzCallout6.png)
          endif
        ; End printing

        ; Recursively call this entry for all children of the current Struct.
        ; This is a single call, passing all children to the next level:
        if (pStruct->$membercount > 0) 
          call PRINT_STRUCT(pStruct->*, $concat(pMargin, "  ")) ![Reference to callout number 7](../images/zzCallout7.png)
        endif
      endif
    
    end ;- entry PRINT_STRUCT

![Callout number 1](../images/zzCallout1.png)|  When a collection is passed in, the entry calls itself for each Struct in the collection.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  When a single Struct is passed in (or, more precisely, one collection with $collsize = 1), it is printed.  Struct functions $istags and $isLeaf  are used to determine the nature of the Struct so that the output can be formatted correctly.  
![Callout number 3](../images/zzCallout3.png)|  The Struct is a tag, so print a [$tags] label.  
![Callout number 4](../images/zzCallout4.png)|  If the Struct is a scalar Struct, print it. This is needed only when handling a Struct that has both a scalar value and children. For more information, see Struct Leaves.  
![Callout number 5](../images/zzCallout5.png)|  If the Struct is a leaf, print the name and value.  
![Callout number 6](../images/zzCallout6.png)|  If the Struct has tags, recursively call the entry to print them.  
![Callout number 7](../images/zzCallout7.png)|  If the Struct has children ($membercount > 0), the entry calls itself for each member.  

**Related Information**  

[$istags](istags.md "Checks whether the Struct is a $tags Struct containing annotations.")

[$isLeaf](isleaf.md "Checks whether a Struct member is an end point of the Struct tree.")

[$isScalar](isscalar.md "Checks whether a Struct node is a scalar Struct.")

[$concat](concat.md "Concatenate up to 5 strings.")