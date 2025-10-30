[📋 Table of Contents](../toc.md)

---

# Complex Data Structures

Complex data usually features one or more levels of nested data and is often represented as a tree-like structure. Uniface component structures, XML data, and JSON strings are typical examples of complex data structures.

## Uniface Component Structures

The Structure pane of the Uniface Component Editor shows the component structure as a tree. 

![Note icon](../images/note_icon.gif)Note: The actual runtime component structure is more complex, because the Structure pane does not contain the real data or represent entity occurrences.

Figure 1. Uniface Component Structure  
![Component Structure](../images/ComponentStructureWithCallouts.png) ![Callout number 1](../images/zzCallout1.png)|  Component  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Component entity (non-modeled)  
![Callout number 3](../images/zzCallout3.png)|  Labels  
![Callout number 4](../images/zzCallout4.png)|  Component entity (modeled)  
![Callout number 5](../images/zzCallout5.png)|  Fields  
![Callout number 6](../images/zzCallout6.png)|  Nested component entity.   
  
## XML and XHTML

XML and XHTML data is also complex, and can include constructs for which Uniface has no equivalents. Consider the following XML code:

     <?xml version="1.0" encoding="utf-8"?>![Reference to callout number 1](../images/zzCallout1.png)
    <book>![Reference to callout number 2](../images/zzCallout2.png)
     <title>Installation Guide</title>
    ![Reference to callout number 3](../images/zzCallout3.png)
     <author>Uniface B.V.</author>
     <frontmatter>
        <toc/>![Reference to callout number 4](../images/zzCallout4.png)     <!-- Generated Table of Contents --> ![Reference to callout number 5](../images/zzCallout5.png)
        <preface>This book describes how to install the product.</preface>
     </frontmatter>
     <chapter> ![Reference to callout number 6](../images/zzCallout6.png)
        <title>Requirements</title>
        <p>Before installing the components, make a plan for what you need 
           to accomplish and the components that will support these goals.</p>
        <p>After installing the components, you will probably want to perform
           some preliminary configuration. </p>
    	</chapter>
     <chapter> ![Reference to callout number 6](../images/zzCallout6.png)
        <title>Installation</title>
        <section>
          <title>Attach the drive to the system</title>
          <note type="caution">![Reference to callout number 7](../images/zzCallout7.png)  You must be grounded before doing this.</note>
          <ol>
            <li>Find an empty bay for your drive.</li>
            <li>Remove the drive from its electrostatic bag.</li>
            <li>Screw the drive in to the frame.</li>
            <li>Attach the multi-colored power cord to the drive.</li>
            <li>Attach the cable that connects your hard drive to the motherboard.
                <p>See the Figure 5.</p></li> </ol> ![Reference to callout number 8](../images/zzCallout8.png)
        </section>
     </chapter>
    ...
    </book>

![Callout number 1](../images/zzCallout1.png)|  XML declaration.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  XML element containing other elements. (book contains title, author, front matter, and multiple chapters).  
![Callout number 3](../images/zzCallout3.png)|  XML element contains text data.  
![Callout number 4](../images/zzCallout4.png)|  XML element defined, but contains no data.  
![Callout number 5](../images/zzCallout5.png)|  XML comment; its content is related to its position in the document.  
![Callout number 6](../images/zzCallout6.png)|  Multiple elements with same name.  
![Callout number 7](../images/zzCallout7.png)|  XML element has attribute that contains text data. (type = "caution")  
![Callout number 8](../images/zzCallout8.png)|  XML element contains both text data and other elements.  
  
## Transformations

Uniface, XML, and JSON use constructs that cannot be directly interpreted by the other format. They need to be transformed, and the way in which they are transformed can vary a great deal. As a developer, you therefore need complete control over how to manipulate and convert the data.

To transform complex data from one format to another, or to extract specific data from it, you need to assign the data to a variable or parameter of type struct, and manipulate it using Proc operators and functions.

**Related Information**  

Structs

[Assigning Values to Structs](assigningAndReferencingStructs.md "Structs are assigned to Structs either by reference or by value.")

Proc for Manipulating Structs