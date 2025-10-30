[📋 Table of Contents](../toc.md)

---

# Example: Using Special Characters and Reserved Words as Member Names

To enable member names to include spaces, special characters, or reserve names, use quotation marks around the member names when assigning them.

     entry MEMBER_NAME_CHARSET
    variables
      struct vStruct
    endvariables
    
      #comment Using DQ for double quotes to improve readability:
      #define DQ %%"%%%
      call printHeader("MEMBER_NAME_CHARSET") ; display entry header in the message frame
    
      ; Use a space in a member name, and display the result:
      vStruct->"a name" = "abc"     ![Reference to callout number 1](../images/zzCallout1.png)
      putmess "Member names can include spaces when using quotes:"
      putmess $concat("  For Struct [a name], vStruct-><DQ>a name<DQ> returns: ", %\
                      vStruct->"a name")
      putmess vStruct->$dbgstring
    
      ; Use names that conflict with, for example, Struct functions
      vStruct->membername = $newstruct ![Reference to callout number 2](../images/zzCallout2.png)
      vStruct->membername->"$name" = "dollarname" ![Reference to callout number 3](../images/zzCallout3.png)
      putmess "Member names can match Struct function names:"
      putmess vStruct->membername->$dbgstring
      putmess "  membername->$name   = %%(vStruct->membername->$name)%%%"
      putmess "  membername-><DQ>$name<DQ> = %%(vStruct->membername->"$name")%%%"
    
    end ; entry MEMBER_NAME_CHARSET

![Callout number 1](../images/zzCallout1.png)|  Create a Struct with member 'a name' and assign it a value of abc.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Add another Struct called 'membername'  
![Callout number 3](../images/zzCallout3.png)|  Add a member to membername called '$name' (which is the name of a Struct function), and assign it the value dollarmember.  
  
Output in the message frame:

     ===============================
           MEMBER_NAME_CHARSET
    ===============================
    Member names can include spaces:
    []
      [a name] = "abc"
    
     For Struct [a name], vStruct->"a name" returns: abc
    Member names can match Struct functions names:
    [membername]
      [$name] = "dollarname"
    
      membername->$name   = membername
      membername->"$name" = dollarname

**Related Information**  

[$name](name.md "Get or set the name of a Struct member, as it is known to its parent.")