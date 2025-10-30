[📋 Table of Contents](../toc.md)

---

# Create a Form for the User Interface

In this step, we create a Form component called SALES_ORDER which will provide the user interface for maintaining sales orders. 

## Before You Begin

Before starting this step, you must have defined the SALES application model. For more information, see [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.")..

  1. Define a form called SALES_ORDER.

     1. From the Start Page, click Form, or choose Editors ► Form.

![Shortcut to Form Editor in Desktop theme on Start Page](../images/formEditorLink.png)
     2. In the Component Name field, enter: `SALES_ORDER`, and click OK.

![Open Component form for new SALES_ORDER form](../images/defineFormSalesOrder.png)

A dialog appears with the message: Specified Component SALES_ORDER does not exist. Create new Component?

     3. When prompted whether you want to create a new component, click Yes.

     4. When prompted whether you want to use a component template, click No. 

The Component Editor is started and shows the newly created SALES_ORDER form.

![Component Editor for forms](../images/formEditor.png) ![Callout number 1](../images/zzCallout1.png)|  The Component Editor is a collection of tools for defining the contents, layout, properties, and Proc code of the component.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The Structure pane displays the component's data structure, which determines the data structure available to the component for database I/O and procedural processing. It enables you to select the object whose properties and triggers you want to edit. For more information, see [Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other."). ![Note icon](../images/note_icon.gif)Note:  In forms and reports, the component structure is defined using the Layout Editor. In other types of components, it is defined in the Structure pane itself.   
![Callout number 3](../images/zzCallout3.png)|  The Proc Editor enables you to enter Proc code in the triggers associated with the component, and each entity and field it contains. It shows the contents of the selected trigger of the current object. Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties. It is written in code containers known as triggers, most of which correspond to system and user events. Some triggers, such as Local Proc Modules and Operations are containers for Proc modules, such as operations and entries, that must be explicitly called from other code. For more information, see [Proc Language](Proc.md "Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties.").  
![Callout number 4](../images/zzCallout4.png)|  The Triggers lists the triggers available for the object selected in the Structure. Icons indicate whether the there is code in the trigger and whether it is inherited from the application model. Select a trigger to open it in the Proc Editor.  
![Callout number 5](../images/zzCallout5.png)|  The Tags pane shows an alphabetical list of Proc operations and entries declared in the selected trigger. This is especially useful in Operations and Local Proc Modules triggers.  
![Callout number 6](../images/zzCallout6.png)|  The Layout Editor is used to define both the form's data structure and layout. For more information, see [Layout Editors](layoutEditors.md "The component editor for forms, reports, and server pages includes a layout editor that enables you to graphically define the structure and layout of the component."). If you do not see the Layout Editor, choose View  ► Layout Editor, or click the icon  ![Layout icon](../images/layout_icon.png)in the Component Editor toolbar.   
![Callout number 7](../images/zzCallout7.png)|  The Tool Palette enables you to select the type of object you want to define.   
![Callout number 8](../images/zzCallout8.png)|  The Status box displays the name and dimensions of the selected object.   
  
  2. Define a component entity based on the ORDER entity in the application model.

     1. With the Layout Editor in the foreground, select the Entity icon  ![Entity icon](../images/entity_icon.png) in the Tool Palette. 

     2. Use the cursor to draw a rectangle in the Layout Editor.

It is best to make the rectangle large enough to contain all the fields, for example, 8020 characters.

![SALES_ORDER form layout showing unnamed entity](../images/drawEntityORDER.png)

     3. Select the entity rectangle, right-click, and choose Rename from the context menu.

     4. Select Model: SALES and Entity: ORDERS, and click OK. 

Now entity rectangle is called ORDERS.SALES. 

  3. Load fields into the ORDERS component entity.

     1. Ensure that the ORDERS rectangle is selected. From the menu, choose Edit ► Load Fields.

     2. Click the Select All  button to select all the fields, and click OK.

![Load Fields form for ORDER entity \(Vertical layout\)](../images/loadFieldsORDER.png)

![Tip icon](../images/tip_icon.jpg)Tip: If a dialog box appears with the message: Entity too small for selected fields, you can either click Cancel  and make the entity rectangle larger, or click Edit and edit the Width fields. 

The fields are loaded into the entity area.

![SALES_ORDER form layout](../images/loadedORDER.png)

Notice that the entity and fields are also visible in the Structure pane. 

![Component data structure showing ORDERS entity, its fields and labels.](../images/structureORDERSForm.png)

You can use this to navigate to the objects in the structure so that you can edit their properties and Proc.

  4. Change the width of the STATUS field in the layout. Select the field and drag the right handle to a width of at least 17 characters. 

The default field width of STATUS field is 2 characters, which is enough to store the field value but not to display the representation. Enlarging the field in the layout makes it large enough to display the representations in the drop-down list, but has no effect on the field size in the database.

  5. Make the SHIPTO field 3 characters high. Use Shift+Click to select the STATUS field and label ,and the TOTAL field label, and move them down 2 characters, to leave room for the larger SHIPTO field.

![SALES_ORDER form layout showing enlarged Status field](../images/enlargedFieldsInLayout.png)

  6. Define an inner component entity based on the ORDERLINE entity in the application model.

     1. Select the Entity icon in the Tool Palette. 

     2. Draw another entity inside ORDERS and rename it ORDERLINE.

![SALES_ORDER form layout with inner entity](../images/drawEntityORDERLINE.png)

  7. Load fields into the ORDERLINE entity.

     1. Select the rectangle ORDERLINE and, from the menu, choose Edit ► Load Fields.

     2. Select all fields _except_ ORDERNUM and click OK.

![Load Fields for ORDERLINE \(Vertical Layout\)](../images/loadFieldsORDERLINE.png)

The ORDERNUM field is not required because the ORDERS and ORDERLINE entities are related. Uniface automatically handles the foreign key transport when these entities are drawn in a component.

![SALES_ORDER form layout with ORDERLINE](../images/loadedORDERLINE.png)

  8. Add Proc code to automatically calculate the totals.

The TOTAL and LINE_TOTAL fields are non-database fields, so their values are not stored. Instead, they can be automatically calculated every time an order is displayed or modified.

     1. In the Structure, select the SALES_ORDER component.

The triggers that belong to the component are displayed in the Triggers pane. Those that already contain Proc code have green icons.

     2. Select the Local Proc Modules trigger, and add the following Proc code in the Proc Editor:
            
            entry calcTotals
              TOTAL.ORDERS = 0                         ;initialize field value
              forentity "ORDERLINE"                   ;loop through each ORDERLINE entity
                LINE_TOTAL = UNIT_PRICE * QUANTITY    ;calculate the LINE_TOTAL
                TOTAL += LINE_TOTAL                   ;calculate the TOTAL
              endfor
            end

The Local Proc Modules trigger is used to define Proc _entries_. These are Proc modules that are local to the component that can only be called from within the component. 

The calcTotals entry can now be called from other triggers in the component.

     3. Select the UNIT_PRICE field.

Notice that it has a different list of triggers than the component or entity.

     4. In the Value Changed trigger, add the following Proc instruction to invoke the calcTotals Proc module:
            
            call calcTotals

     5. Add the same code to the Value Changed trigger of the QUANTITY field.

     6. Add the following code in the Occurrence Gets Focus trigger of the ORDERS entity.
            
            if(ORDERNUM.ORDERS !="") ; if ORDER occurrence is not empty
             call calcTotals
            endif

This ensures that the value of the LINE_TOTAL.ORDERLINE and TOTAL.ORDERS fields are calculated each time the price or quantity in an order line is changed.

**Further Reading**  

Component Entities

[Related Component Entities](childComponentEntities.md "Entities are related if they are defined in a relationship in the application model. When used in components, related entities must be nested inside each other so that Uniface can enforce the relational integrity. Uniface understands that the primary key of the one entity is also the foreign key of the many entity, and synchronizes updates for you.")

[Constructing Components](definingComponents_Intro.md "During component construction, you define various types of components for accessing, displaying, and manipulating data. You can also incorporate non-uniface components by defining or importing signatures for them.")

**Next topic:** [Compile and Test the Component](tutorialCompileTestForm.md "In this step, we compile and test the form, creating some orders and their order lines, storing and retrieving the data.")