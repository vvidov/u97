[📋 Table of Contents](../toc.md)

---

# Create a Static Server Page

In this step, we create a simple static server page (USP) and add the ORDER entity and fields to its component structure. 

## Before You Begin

Before starting this step, you must have defined the SALES application model. For more information, see [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.")..

  1. Define the static server page.

     1. From the Start Page, choose Web, then click Static Server Page.

![Shortcut to Component Editor for Static Server Page](../images/uspEditorLink.png)

Alternatively, choose Editors ► Static Server Page from the menu. 

     2. In the Component Name field, enter: SALESS_ORDER, and click OK.

![Create a new component called SALESS_ORDER](../images/defineSALESS_ORDER.png)

     3. When prompted whether you want to create a new component, click Yes.

     4. When prompted whether you want to use a component template, click No. 

The Component Editor and Server Page Layout Editor are opened for you to edit SALESS_ORDER.

The Component Editor enables you to define the component structure, properties, and triggers, and the Server Page Layout Editor enables you to create the HTML layout. 

Notice that the Component Editor has special icons in the toolbar for creating the data structure, and the Server Page Layout Editor is an HTML editor. In the Layout Editor, the edit mode HTML Tags shows the HTML element boundaries; the Status bar shows the position of the cursor in the element hierarchy.

![Server Page Editor](../images/serverPageEditor_USP.png)

![Tip icon](../images/tip_icon.jpg)Tip: If you do not see the Layout Editor, choose View  ► Layout Editor from the menu of the Uniface Development Environment.

  2. Add the ORDERS entity to the component structure. 

The component structure determines the data structure available to the component for database I/O and procedural processing.

     1. Click the entity icon in the Component Editor toolbar.  ![Insert Entity as Child icon](../images/icEntityAsChild.png)

Alternatively, right-click the root node in the Structure, and choose Insert Entity ► As Child from the context menu.

     2. Select the created entity node and, from the pop-up menu, choose Rename.

     3. In the Rename Entity dialog, click the >> button next to Model Name and choose the SALES model, then select the ORDERS entity, and click OK.

The Structure tree now shows an entity node with name ORDERS.SALES. 

  3. Load the fields of the ORDERS entity into the component structure.

     1. Select ORDERS.SALES in the Structure.

     2. From the menu, choose Edit ► Load Fields.

     3. In the Load Fields dialog, click the X button to the left of Field Name to select all fields.

     4. Ensure that Include Labels is selected and click OK. 

![Load Fields dialog for ORDERS entity](../images/loadFieldsORDERS.png)

The Structure tree now shows a set of labels and fields as child nodes of the entity node with name ORDERS.SALES.

![Component Structure for SALESS_ORDER](../images/structureUspOrder.png)

  4. Define the layout. Start by inserting the component fields into the layout.

The layout of a USP component is defined using HTML, including Uniface-specific elements. The integrated Layout Editor is a graphical HTML editor capable of all types of HTML layout manipulations.

     1. In the Component Editor, choose Edit ► Copy as HTML from the menu.

     2. In the Copy Uniface Objects to Clipboard dialog, select the entity and all its labels and fields. Choose Vertical Table for the Layout Style, then click OK. 

![Tip icon](../images/tip_icon.jpg)Tip: You can use Ctrl+Click to select or de-select multiple items or Shift+Click to select a range of items.

![Copy ORDERS entity as HTML](../images/copyHtmlOrderUsp.png)

This generates an HTML layout based on the selected structure elements and puts that HTML on the clipboard.

  5. In the Layout Editor, put the cursor on the place you want to insert and then paste the content of the clipboard into the layout. 

An HTML table is inserted according to the Entities Layout Style. 

Figure 1. Normal Layout  
![Layout of SALESS_ORDER](../images/layoutOrderUspOrders.png)

![Note icon](../images/note_icon.gif)Note: It is also possible to copy and paste the component structure, starting in the Layout Editor instead of the Structure Editor. To do so, choose Insert ► Insert Uniface Object.

  6. Examine the layout and binding.

The table represents the entity. The labels are inside the first column and the fields in the second column. Each row represents one label/field combination. 

To find out which layout elements are bound to Uniface elements, you can position the cursor over an element to display a tooltip. 

     1. Move the mouse over the edit box in the upper right cell.

A tooltip shows the Uniface field represented by the element: field: ORDER_ID.ORDER.SALES.

![Tooltip for ORDER_ID field in USP](../images/layoutFieldTooltip.png)

     2. Move the mouse over the label in the upper left cell. 

A tooltip shows the Uniface label represented by the element: label: ORDER_ID.ORDER.SALES.

     3. Select the field in the lower right cell. Notice that the selection bar at the bottom of the Layout Editor shows the selected HTML branch, including the Uniface HTML tags <x-entity>, <x-occurrence>, and <x-subst>: 

![Status Bar of Layout Editor showing HTML structure](../images/selectionBarUsp.png)

The <form> element is a standard HTML element that defines the server page data content. Unlike dynamic server pages, which use standard HTML elements and can isolated parts of the server page for updating, the entire contents of the form element are updated each time data is loaded or submitted in a static server page.

     4. To see the binding information in the Source view, click the Source tab.

![Source View showing binding](../images/selectionBarUsp.png)

  7. Compile the component and test it.

     1. From the menu of the Uniface Development Environment, select File ► Compile.

The Test Server Page  dialog is displayed.

![Test Server Page dialog of SALESS_ORDER](../images/testUspDlg.png)

     2. When the Test Server Page dialog is displayed, click OK.

The specified server page is displayed in your preferred browser, as specifed in the Test Browser property of the Test Mode Preferences. (Choose Utilities ► Preferences ► Test Mode.) 

Notice that actual field labels are now displayed.

![Test SALESS_ORDER](../images/chromeOrderUsp1.png)

     3. Click in the Status field to display the drop-down menu.

The Menu HTML control displays the representations of the values.

![Status dreop-down menu in SALESS_ORDER](../images/chromeStatusDropdown.png)

**Next topic:** [Add Entity Control Buttons](tutorialWebUsp_AddEntityControls.md "In this step, we add buttons to the static server page so that we can create, save, and retrieve data. We also enable field validation and provide feedback to the user on the success and errors.")