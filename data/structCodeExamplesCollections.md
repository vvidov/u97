[📋 Table of Contents](../toc.md)

---

# Example: Struct Collections

This example demonstrates that a struct variable is always a reference to a collection of Structs, and shows how you can work with collections. 

A collection of one looks and works like a reference to a single Struct, but it remains a collection for which $collSize returns 1. 

     entry STRUCT_COLLECTIONS
    variables
      struct vStruct1, vStruct2, vSomeStructs, vOriginalCollection
      numeric i
      string vDescr
    endvariables
    
      call printHeader("STRUCT_COLLECTIONS") ; display entry header in the message frame
    
      ; Prepare two structs
      vStruct1->$name = "Struct1"
      vStruct2->$name = "Struct2"
    
      ; Assign a member to the collection 'a',
      ; overwriting any existing members named 'a'
      vStruct1->a    = "A1"  
      vStruct1->a{2} = "A2"  ; Add a member at position 2
      vStruct1->a{-1} = "A3" ; Append new member at end
      vStruct1->b    = "B"
      putmess vStruct1->$dbgstring  ![Reference to callout number 1](../images/zzCallout1.png)
    
      ; The collection size of vStruct1->a (=3) and vStruct1->* (=4 all children)
      putmess "The collection size of vStruct1->a is %%(vStruct1->a->$collsize)%%%"
      ; Use the collection operator ->* to get all references to all children of a Struct
      putmess "The collection size of vStruct1->* is %%(vStruct1->*->$collsize)%%%" ![Reference to callout number 2](../images/zzCallout2.png)
      ; Result:  The collection size of vStruct1->a is 3
      ;          The collection size of vStruct1->* is 4
    
      ; Looping over the collection vStruct1->a:
      putmess "%%^Loop over all members of vStruct1->a:"
      i = 1
      while (i <= vStruct1->a->$collSize) ![Reference to callout number 3](../images/zzCallout3.png)
        putmess "  vStruct1->a{%%i%%%} has value %%(vStruct1->a{i})%%%"
        i = i + 1
      endwhile
    
      ; Before reassigning Structs, save a reference to the original 
      vOriginalCollection = vStruct1->a   ![Reference to callout number 4](../images/zzCallout4.png)
    
      ; Update one specific member:
      vStruct1->a{1} = "A1 - updated"     ![Reference to callout number 5](../images/zzCallout5.png)
      putmess "%%^Updated vStruct1->a{%%1%%%}: %%(vStruct1->a{1})%%%"
     
      ; A collection of multiple Structs has no value: ![Reference to callout number 6](../images/zzCallout6.png)
      putmess "%%^A collection of multiple Structs always returns an empty value"
      putmess "  vStruct1->a = %%(vStruct1->a)%%%" 
     
      ; A collection with only one Struct behaves like a single Struct:
      vStruct1->a = "A1 - collection reassigned"
      putmess "However, if the collection contains a single Struct,"
      putmess " it is treated as a single Struct:"
      putmess "   vStruct1->a    = %%(vStruct1->a)%%%"
      putmess "   vStruct1->a{1} = %%(vStruct1->a{1})%%%"
    
      ; Restore the original collection
      vStruct1->a = vOriginalCollection   ![Reference to callout number 4](../images/zzCallout4.png)
    
      ; ========================================================
      ;                  == Struct Functions ==   ![Reference to callout number 7](../images/zzCallout7.png)            
      
      putmess "%%^Using Struct functions on collections:"
      putmess "  All Structs vStruct1->a share the same name: [%%(vStruct1->a->$name)%%%]"
      reset $procerror
      putmess "    but not all vStruct1->*                  : [%%(vStruct1->*->$name)%%%]"
      vDescr = $item("DESCRIPTION", $procerrorcontext)
      putmess "    Proc error: %%$procerror%%%: %%vDescr%%%"
      putmess "  All Structs vStruct1->* share their parent : %\
       [%%(vStruct1->*->$parent->$name)]"
      vSomeStructs{1} = vStruct1->*
      vSomeStructs{-1} = vStruct1
      reset $procerror
      putmess "    but not all Structs in any collection    : [%%(vSomeStructs->$parent)]"
      vDescr = $item("DESCRIPTION", $procerrorcontext)
      putmess "    Proc error: %%$procerror%%%: %%vDescr%%%"
    
      ;  Manipulating collections using Struct functions:
      putmess "%%^Manipulating structs in collections: Assign $parent:"
      vStruct1->a->$parent = vStruct2            ![Reference to callout number 8](../images/zzCallout8.png)
      putmess "  The members 'a' have moved to vStruct2:"
      putmess vStruct1->$dbgstring
      putmess vStruct2->$dbgstring
    
      putmess "%%^Manipulating Structs in collections: Assign $name:"
      putmess "  Members 'a' renamed to 'AAA':"
      vStruct2->a->$name = "AAA"                 ![Reference to callout number 9](../images/zzCallout9.png)
      putmess vStruct2->$dbgstring

      ; ========================================================
      ;                 == Struct Assignment ==
    
      ; Assign a subnode to each 'a' member:
      vStruct2->*->x = "xyz"                     ![Reference to callout number 10](../images/zzCallout10.png)
      putmess "%%^Member 'x' assigned to all Structs in a collection:"
      putmess vStruct2->$dbgstring
    
    end ;- entry STRUCT_COLLECTIONS

![Callout number 1](../images/zzCallout1.png)|  Struct1 has the following structure:

     [Struct1]
      [a] = "A1"
      [a] = "A2"
      [a] = "A3"
      [b] = "B"

---|---  
![Callout number 2](../images/zzCallout2.png)|  A struct variable is a reference to any number of Structs. Thus this statement:  structVar = aStruct->* assigns the references to all children of aStruct to structVar. The collection operator ->*is used to access all references to all children of a Struct.

     The collection size of vStruct1->a is 3
    The collection size of vStruct1->* is 4  
  
![Callout number 3](../images/zzCallout3.png)|  Use the $collSize Struct function to control the number of iterations in a while block that loops over the Struct.

     Loop over all members of vStruct1->a:
      vStruct1->a{1} has value A1
      vStruct1->a{2} has value A2
      vStruct1->a{3} has value A3

![Callout number 4](../images/zzCallout4.png)|  For more information, see Example: Using Members after Member Reassignment.  
![Callout number 5](../images/zzCallout5.png)|  You can update a specific member of a collection (even if it has no name) using the index operator ->{n}

     Updated vStruct1->a{1}: A1 - updated  
  
![Callout number 6](../images/zzCallout6.png)|  A collection of more than one Struct returns an empty value, but if the collection has only one Struct, it is treated as a single Struct.

     A collection of multiple Structs always returns an empty value
         vStruct1->a = 
    However, if the collection contains a single Struct,
     it is treated as a single Struct:
       vStruct1->a    = A1 - collection reassigned
       vStruct1->a{1} = A1 - collection reassigned

![Callout number 7](../images/zzCallout7.png)|  Struct functions and assignments on vStruct1->a apply to all Structs in a collection. $dbgstring is a good example: vStruct1->*->$dbgstring prints the collection of all children.  Some other Struct functions are meaningful only under certain conditions. For example:

     Using Struct functions on collections:
      All Structs vStruct1->a share the same name: [a]
        but not all vStruct1->*                  : []
        Proc error: -1151: Structs do not have a common name or parent
      All Structs vStruct1->* share their parent : [Struct1]
        but not all Structs in any collection    : []
        Proc error: -1151: Structs do not have a common name or parent  
  
![Callout number 8](../images/zzCallout8.png)|  Only one line of code is needed to move all members a from Struct1 to Struct2:  vStruct1->a->$parent = vStruct2 

     Manipulating structs in collections: Assign $parent:
      The members 'a' have moved to vStruct2:
    [Struct1]
      [b] = "B"
    
    [Struct2]
      [a] = "A1"
      [a] = "A2"
      [a] = "A3"  
  
![Callout number 9](../images/zzCallout9.png)|  Only one line of code is needed to rename multiple Structs. vStruct2->a->$name = "AAA"

     Manipulating Structs in collections: Assign $name:
      Members 'a' renamed to 'AAA':
    [Struct2]
      [AAA] = "A1"
      [AAA] = "A2"
      [AAA] = "A3"

![Callout number 10](../images/zzCallout10.png)|  Only one line of code is needed to add a new member to multiple Structs:  vStruct2->*->x = "xyz"

     Member 'x' assigned to all Structs in a collection:
    [Struct2]
      [AAA]
        "A1"
        [x] = "xyz"
      [AAA]
        "A2"
        [x] = "xyz"
      [AAA]
        "A3"
        [x] = "xyz"