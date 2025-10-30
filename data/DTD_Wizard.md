[📋 Table of Contents](../toc.md)

---

# DTD Wizard

The DTD Wizard is part of the DTD Editor. The DTD Wizard simplifies the task of writing and maintaining DTDs by presenting DTDs graphically, using familiar Uniface icons. In particular, the DTD Wizard assists in the task of creating DTDs based on application model objects. 

Figure 1. DTD Wizard  
![Graphical content.](../images/DtdWizard.png)

The DTD Wizard is divided into two panes: 

  * The DTD Tree is displayed on the left-hand side of the Wizard. The DTD Tree shows all the element declarations in the DTD as a tree structure, with each element declaration represented as a node in the tree. You can select items in the DTD Tree by clicking on them. 

  * The right-hand side of the DTD Wizard shows a list of all the DTD declarations linked to the current node in the DTD Tree. The list view also shows how the element names are mapped to Uniface field and entity names. 

Using the DTD Wizard, you can create syntactically valid DTDs without any knowledge of DTD syntax. To add, remove, rename, or otherwise modify an object in your DTD, right-click on the object in DTD Tree and select an action from the pop-up menu. 

## DTD Tree

DTDs declare elements that serve different roles in the XML stream. Some elements represent Uniface entities, and others represent fields. One element is the root element of the streamit encloses all the other elements in the stream, but it does not represent any Uniface object. 

The DTD Tree uses icons to show the role of the elements declared by the DTD: 

  * Root elementall DTDs define an element that encloses all other elements in an XML stream. This element is called the root element. The root element is not mapped to any Uniface object. 

  * Entitieselements that represent Uniface entities are displayed using the standard Uniface entity icon. 

  * Fieldselements that represent Uniface fields are displayed using the standard Uniface field icon. 

  * Root elementthis element is displayed as a purple icon. 

## List View

The list view displays information about the currently selected node in the DTD Tree. In addition to showing icons described for the DTD tree, the list view displays the following icons: 

  * Attributesthese are represented by a green icon. 

  * The multiplicity operator (which determines how many times an element can occur in the XML stream) is represented by a red icon. 

![Note icon](../images/note_icon.gif)Note: 

The DTD Wizard always sets the multiplicity operator for all entity elements to * (the element may occur zero to many times in the stream). Field elements are always constrained to appear exactly once per occurrence of their enclosing entity element. 

If it is necessary to change the multiplicity operator for an element, you have to edit the DTD in the Define DTD form of the DTD Editor. 

Table 1. XML Multiplicity Operators Operator  |  Description   
---|---  
* |  The element may occur zero, once, or many times within its parent element.   
? |  The element may occur zero or once within its parent element.   
+ |  The element may occur once or many times within its parent element.   
_No operator_ |  The element must always occur once within its parent element.   

**Related Information**  

XML Facilities