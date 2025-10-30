[📋 Table of Contents](../toc.md)

---

# Example: Finding a Matching Struct

The following example Proc module returns the first Struct node with a specified value in a Struct or collection of Structs. It demonstrates the use of iteration and recursion, access operators, and Struct functiions. 

![Callout number 1](../images/zzCallout1.png)| Define Struct parameters and variables. This module takes two IN parameters, a Struct or collection of Structs, and a value to search for.  
---|---  
![Callout number 2](../images/zzCallout2.png)| Get the total number of Structs using the $collsize function.  
![Callout number 3](../images/zzCallout3.png)| If it is a collection of structs, for each Struct, recursively call this Proc module until a match is found.  
![Callout number 4](../images/zzCallout4.png)| If it is a single Struct, get the number of members using the $membercount function.  
![Callout number 5](../images/zzCallout5.png)| For each member, check whether it is a Struct leaf using the $isLeaf function, and evaluate whether the value matches.  
![Callout number 6](../images/zzCallout6.png)| If it is a Struct node (that is, not a leaf), recursively call this Proc module until a match is found.  
![Callout number 7](../images/zzCallout7.png)| If no match is found, return an empty string.  

    entry findFirstMatch
     returns struct
     params   ![Reference to callout number 1](../images/zzCallout1.png)
       struct pStruct: in
       string pMatchValue: in
     endparams
     variables
      struct vNextChild, vMatch
      numeric i, vTotalStructs, vTotalMembers
     endvariables
    
      vTotalStructs = pStruct->$collsize ![Reference to callout number 2](../images/zzCallout2.png)
      if (vTotalStructs > 1) ![Reference to callout number 3](../images/zzCallout3.png)
        i = 1
        while (i <= vTotalStructs)
          vMatch = findFirstMatch(pStruct{i}, pMatchValue)
          if (vMatch != "")
            return vMatch
          endif
          i = i + 1
        endwhile
      else                                 
        vTotalMembers = pStruct->$membercount ![Reference to callout number 4](../images/zzCallout4.png)
        i = 1                                 
        while (i <= vTotalMembers)
          vNextChild = pStruct->*{i}
          if (vNextChild->$isLeaf) ![Reference to callout number 5](../images/zzCallout5.png)
            if (vNextChild == pMatchValue)
              return vNextChild
            endif
          else
            vMatch = findFirstMatch(vNextChild, pMatchValue) ![Reference to callout number 6](../images/zzCallout6.png)
            if (vMatch != "")
              return vMatch                
            endif
          endif
          i = i + 1
        endwhile
      endif
      return "" ![Reference to callout number 7](../images/zzCallout7.png)
    
    end ;- entry findFirstMatch