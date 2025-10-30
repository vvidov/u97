[📋 Table of Contents](../toc.md)

---

# Example: Tags Inheritance

This example demonstrates that annotations (tags) are also copied when copying a Struct. However, when assigning a scalar value to a Struct, source tags are not affected.

     entry TAGS_INHERITANCE
    variables
      struct vStruct1
    endvariables
    
      call printHeader("TAGS_INHERITANCE") ; display entry header in the message frame
    
    ; Tags inheritance when copying a Struct:
      ; Build a Struct and assign annotations (tags) tag (annotation):
      vStruct1->member1 = "value A"
      vStruct1->member1->$tags->someTags = "tag value A" ![Reference to callout number 1](../images/zzCallout1.png)
      vStruct1->member2 = "value B"
      vStruct1->member2->$tags->someTags = "tag value B"
      putmess "Struct with annotations: "
      putmess vStruct1->$dbgstring
    
      ; Overwrite member2 with a copy of member1;
      vStruct1->member2 = vStruct1->member1 ![Reference to callout number 2](../images/zzCallout2.png)
      putmess "The original tags are replaced when a new Struct is assigned:"
      putmess vStruct1->member2->$dbgstring
    
    ; Tags inheritance when assigning a scalar value
      ; Assign a new value to member2: 
      vStruct1->member2 = "updated value" ![Reference to callout number 3](../images/zzCallout3.png)
      putmess "The tags are not affected when a scalar value is assigned:"
      putmess vStruct1->member2->$dbgstring
    
    end ;- entry TAGS_INHERITANCE

![Callout number 1](../images/zzCallout1.png)|  Use the $tags Struct function to assign an annotation to a Struct. 

     ===============================
           TAGS_INHERITANCE
    ===============================
    Struct with annotations: 
    []
      [member1] = "value A"
        [$tags]
          [someTags] = "tag value A"
      [member2] = "value B"
        [$tags]
          [someTags] = "tag value B"  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Copy the Struct member1 to member2. This copies the Struct by value, replacing the original member2. In this case the tags are also copied.

     The original tags are replaced when a new Struct is assigned:
    [member2] = "value A"
      [$tags]
        [someTags] = "tag value A"  
  
![Callout number 3](../images/zzCallout3.png)|  When a scalar value is assigned to member2, only the value changes; the tags are unaffected.

     The tags are not affected when a scalar value is assigned:
    [member2] = "updated value"
      [$tags]
        [someTags] = "tag value A"  

**Related Information**  

[Struct Annotations](structAnnotations.md "Struct annotations are descriptive data elements \(also known as tags\) that are used to correctly interpret data in Struts and convert data to and from Uniface component data, XML, and JSON.")

[$tags](tags.md "Get or set annotations for a Struct.")