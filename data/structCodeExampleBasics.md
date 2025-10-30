[📋 Table of Contents](../toc.md)

---

# Example: Struct Basics

This Proc code example demonstrates how multiple references access the same Struct, and that a Struct is deleted when there is no longer a struct variable that refers to it or any of its parents.

     entry STRUCT_BASICS
    variables
      struct vStruct, vPerson  ; declare struct variables
    endvariables
    
    ; --- Build up a Struct ---
    ; Create a Struct
      vStruct = $newstruct         ![Reference to callout number 1](../images/zzCallout1.png)
    
    ; Create Struct members:       ![Reference to callout number 2](../images/zzCallout2.png)
      vStruct->group = $newstruct  
      vStruct->group->person = $newstruct
      vStruct->group->person->firstname = "John"
      vStruct->group->person->email = "john@home.com"
    
    ; Display the Struct in the message frame:
      call printHeader("STRUCT_BASICS")   ; display entry header in the message frame
      putmess "Struct referred to by vStruct: "
      putmess vStruct->$dbgstring  ![Reference to callout number 3](../images/zzCallout3.png)
    
    ; --- Update the Struct using a different variable ---
      vPerson = vStruct->group->person ![Reference to callout number 1](../images/zzCallout1.png)
    
      putmess "Struct referred to by vPerson: "
      putmess vPerson->$dbgstring  ![Reference to callout number 2](../images/zzCallout2.png)
    
      vPerson->email = "john.smith@home.com" ![Reference to callout number 3](../images/zzCallout3.png)
    
      putmess "Struct referred to by vStruct: "
      putmess vStruct->$dbgstring  ![Reference to callout number 4](../images/zzCallout4.png)
      putmess "Note: 'email' changed with vPerson is also changed in vStruct: "
    
    ; --- Delete a Struct ---
      ; Display the parent of vPerson ![Reference to callout number 1](../images/zzCallout1.png)
      putmess "The parent of vPerson is: [%%(vPerson->$parent->$name)%%%]"
    
      ; Assign an empty Struct to vStruct, and display the Structs 
      vStruct = $newstruct         ![Reference to callout number 2](../images/zzCallout2.png)
      putmess "After assigning a new value to vStruct, vStruct points to empty Struct:"
      putmess vStruct->$dbgstring
      putmess "vPerson is still valid: [%%(vPerson->firstname)%%%]"
      putmess "but the parent of vPerson is now invalid: [%%(vPerson->$parent->$name)%%%]"
      putmess "resulting in a Proc error: %%$procerror: %%$item("DESCRIPTION", %\
        $procerrorcontext)"
      
    end ; entry STRUCT_BASICS

The code does the following:

  * Builds up the Struct.

![Callout number 1](../images/zzCallout1.png)|  Create a new empty Struct and assigns it to the struct variable. However, this is not strictly required. The Struct is created on the fly when a member is assigned to the variable.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  Create the members of a Struct. This must be done explicity; members are not created on the fly.  
![Callout number 3](../images/zzCallout3.png)|  Display a representation of the Struct in the message frame using the $dbgString (or $dbgstringplain) Struct function. 
        
        Struct referred to by vStruct: 
        []
          [group]
            [person]
              [firstname] = "John"
              [email] = "john@home.com"  
  
  * Updates the Struct using a different struct variable.

![Callout number 1](../images/zzCallout1.png)|  Get a reference to the person node and assign it to the struct variable vPerson.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Display a representation of the person Struct in the message frame:
        
        Struct referred to by vPerson: 
        [person]
          [firstname] = "John"
          [email] = "john@home.com"  
  
![Callout number 3](../images/zzCallout3.png)|  Change the value of the email member of the person node refered to by vPerson.  
![Callout number 4](../images/zzCallout4.png)|  Display a representation of the main Struct (vStruct) in the message frame:
        
        Member 'email' changed with vPerson is also changed in vStruct: 
        []
          [group]
            [person]
              [firstname] = "John"
              [email] = "john.smith@home.com"  
  
  * Deletes a Struct.

![Callout number 1](../images/zzCallout1.png)|  Show that the parent Struct of the person member can be accessed using vPerson.  ![Note icon](../images/note_icon.gif)Note: When using the -> operator in string substitutions, the expression must be enclosed within parentheses. 
        
        The parent of vPerson is: [group]  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Assign a new member to the vStruct variable. This deletes the Struct that it referred to before. The person Struct remains but has lost its outer context (its direct parent and above), so an attempt to get its parent results in an error.  
          
        After assigning a new value to vStruct, vStruct points to empty Struct:
        [] = ""
        
        vPerson is still valid: [John]
        but the parent of vPerson is now invalid: []
        resulting in a Proc error: -84: Not a valid Handle or Struct specified

**Related Information**  

[Creating and Deleting Structs](creatingStructs.md "Structs are created using the $newstruct Proc function, but they can also be created implicitly. They are removed when there is no longer a parameter or variable that refers to them.")

[Assigning Values to Structs](assigningAndReferencingStructs.md "Structs are assigned to Structs either by reference or by value.")

[$dbgString](dbgstring.md "Get a string that represents the Struct or Struct collection, including annotations.")

[$dbgStringPlain](dbgStringPlain.md "Get a string that represents the Struct or Struct collection, without the annotations \($tags\).")

[$newstruct](newstruct.md "Explicitly create a new Struct with no members")

[$parent](parent.md "Get or set the parent of the Struct node.")