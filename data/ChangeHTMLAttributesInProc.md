[📋 Table of Contents](../toc.md)

---

# Dynamically Change HTML Attributes in Proc

You can use the AttributesOnly widget in dynamic server pages to manipulate HTML in Proc.

In this example, you create a simple dynamic server page that enables the user to press a button to complete change the look and feel of the resulting web page.

  1. Create a DSP, and insert a non-modeled entity with 4 fields defined as follows: 

Field | Widget Type | Initial Value | Characteristic  
---|---|---|---  
Attributes | AttributesOnly |  | Non-database  
MyData | StaticText | This is data to display | Non-database  
SetFormat | CommandButton | Set Format | Control  
ClearFormat | CommandButton | Clear Format | Control  
  
![Graphical content.](../images/attribsStructure.gif)

  2. Program the Detail triggers of these buttons to change the field properties of the ATTRIBUTES field.
         
         ;Detail trigger of SetFormat field
         public web
         $fieldproperties(ATTRIBUTES)="HTML:CLASS=format1"
         
         ;Detail trigger of ClearFormat field
         public web
         $fieldproperties(ATTRIBUTES)="HTML:CLASS=format0"

  3. Copy the data field and buttons into the layout, (Copy as HTML from the Component Editor or Insert Uniface Objects from the Layout Editor). Arrange them as desired.

![Graphical content.](../images/attribsLayout1.gif)

  4. In the Layout Editor, select the MyData field and select Generic Container (div) in the Style drop-down list. This encloses the MyData field in a <div> element. 

  5. Select the <div> element, and choose Bind to Uniface Object from the Edit menu or the context menu. Select Attributes as the field to bind to.

In the Source tab, the code will look like this:

![Graphical content.](../images/attribsSource.gif)

  6. Define the style classes in a CSS style sheet used by the DSP, or inline in the <head> element. 

For example:
         
         <style>
         .format1 {
         font-size: .85em;color:#294e56;
         margin: 0 100px;
         padding: 10px;
         border: 1px solid #73afb7;
         background-color: #fbef99;
         }
         .pagestyle {
         color:#104E8B;
         }
         .format0{
         border-left: none;
         border-right: none;
         font-size: 1em;
         background-color:#FFFFFF;
         }
           </style>

  7. Compile and test the DSP.

At runtime, when the user clicks on the SetFormat button, all the fields inside the <div> tags of the Attributes fields are reformatted according to the format1 style.

Figure 1. Formatting Cleared (CSS: format0)  
![Graphical content.](../images/sttribsRuntime1.gif)

Figure 2. Formatting Set (CSS: format1)  
![Graphical content.](../images/sttribsRuntime2.gif)

**Related Information**  

AttributesOnly