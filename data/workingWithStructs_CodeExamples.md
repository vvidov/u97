[📋 Table of Contents](../toc.md)

---

# Working With Structs: Code Examples

To illustrate how Structs can be manipulated, you can inspect and execute the following Proc code examples.

For a case study in which data is converted from XML to Uniface component entities and back again, see [Example: Struct Conversions](structCodeExamplesConversions.md "This example uses Struct manipulation to transform incoming XML data into Uniface entities so that the data can be updated, and transform it back to original XML format.")

![Tip icon](../images/tip_icon.jpg)Tip:  For your convenience, you can copy the code of all the examples from [Struct Code Examples](structCodeExamples.md "You can copy and paste the code in this topic into a Uniface trigger \(such as the EXEC trigger of a test FORM\).") and paste it into a Uniface trigger (such as the EXEC trigger of a test form). Compile the form, test it, and view the message frame to see the output.

## Print Header Entry

This is a utility entry that use by the other examples to provide a header.

     entry printHeader
    params
      string pEntryName : IN
    endparams
    
        putmess "==============================="
        putmess "  run of %%pEntryName%%%"
        putmess "==============================="
        
    end ;- entry printHeader

**Subtopics**

  * [Example: Struct Basics](structCodeExampleBasics.md)  
This Proc code example demonstrates how multiple references access the same Struct, and that a Struct is deleted when there is no longer a struct variable that refers to it or any of its parents.
  * [Example: Using Special Characters and Reserved Words as Member Names](structCodeExamplesCharsWords.md)  
To enable member names to include spaces, special characters, or reserve names, use quotation marks around the member names when assigning them.
  * [Example: Copying Structs](structCodeExamplesCopy.md)  
This entry demonstrates what happens when copying _references_ to Structs (copy by reference), and copying the Struct itself (copy by value).
  * [Example: Name Inheritance When Copying](structCodeExamplesNameInheritance.md)  
This example demonstrates that when copying a Struct member, the name of the target member is determined by the name specified on the left side, if available, and otherwise by the name of the right-hand side.
  * [Example: Tags Inheritance](structCodeExamplesTagsInheritance.md)  
This example demonstrates that annotations (tags) are also copied when copying a Struct. However, when assigning a scalar value to a Struct, source tags are not affected.
  * [Example: Moving Structs](structCodeExamplesMove.md)  
This example demonstrates how an existing Struct can be inserted as a member of another Struct.
  * [Example: Removing Members](structCodeExamplesDelMembers.md)  
This example demonstrates how Struct members can be removed (detached) from their parent. 
  * [Example: Structs as Parameters](structCodeExamplesParams.md)  
This example consists of four entries that demonstrate how references to a Struct created in one entry or operation are passed to another using IN, OUT or INOUT parameters. 
  * [Example: Identical Member Names](structCodeExamplesSameMemberNames.md)  
This example demonstrates that a Struct may contain multiple members with the same name. 
  * [Example: Using Members after Member Reassignment](structCodeExamplesMemberRefs.md)  
This example demonstrates how you can maintain a reference to original Struct members, even after they have been assigned a new value in the original Struct.
  * [Example: Struct Collections](structCodeExamplesCollections.md)  
This example demonstrates that a struct variable is always a reference to a collection of Structs, and shows how you can work with collections. 
  * [Example: Looping Over Structs](structCodeExamplesLoops.md)  
This example shows how to loop over a Struct to perform actions on the various levels.
  * [Example: Removing Levels from a Struct](structCodeExamplesRemoveLevels.md)  
This example demonstrates how to remove a level from a Struct.
  * [Example: Inserting Levels in a Struct](structCodeExamplesInsertLevels.md)  
This example shows how to insert an additional level into a Struct.
  * [Example: Finding a Matching Struct](findingMatchingStruct_example.md)  
The following example Proc module returns the first Struct node with a specified value in a Struct or collection of Structs. It demonstrates the use of iteration and recursion, access operators, and Struct functiions. 
  * [Struct Code Examples](structCodeExamples.md)  
You can copy and paste the code in this topic into a Uniface trigger (such as the EXEC trigger of a test FORM).