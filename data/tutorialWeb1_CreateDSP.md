[📋 Table of Contents](../toc.md)

---

# Create a Dynamic Server Page for the User Interface

In this step, we create a dynamic server page component, which will provide the user interface for the web application. 

## Before You Begin

Before starting this step, you must have defined the SALES application model. For more information, see [Tutorial: Modeling Application Data](tutorialCreateAppModel_Intro.md "In this tutorial, you will learn how to model entities to represent application data. This is the first step in creating most Uniface applications.")..

  1. Define a dynamic server page (DSP) called SALESW_ORDER.

     1. From the Start Page, choose Web, then click Dynamic Server Page.

![Shotcut to COmponent Editor for Dynamic Server Page \(DSP\)](../images/dspEditorLink.png)

Alternatively, choose Editors ► Dynamic Server Page from the menu. 

     2. In the Component Name field, enter: `SALESW_ORDER`, and click OK.

![Create new DSP component called SALESW_ORDER](../images/createDspSALESW_ORDER.png)

     3. When prompted whether you want to create a new component, click Yes.

     4. When prompted whether you want to use a component template, click No. 

The Component Editor is started and shows the newly created SALESW_ORDER DSP.

Figure 1. Component Editor   
![Server Page Editor](../images/dspEditor.png) ![Callout number 1](../images/zzCallout1.png)|  The Component Editor is a collection of tools for defining the contents, layout, properties, and Proc code of the component.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The Structure pane displays the component's data structure, which determines the data structure available to the component for database I/O and procedural processing. It also specifies the set of data that will be included in communication between the browser and server parts of the DSP component. The client part (presentation) runs in the web browser whereas the server part (business logic) runs in a Web server. For more information, see [Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.").  
![Callout number 3](../images/zzCallout3.png)|  The Proc Editor enables you to enter Proc code in the triggers associated with the component, and each entity and field it contains. It shows the contents of the selected trigger of the current object. Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties. It is written in code containers known as triggers, most of which correspond to system and user events. Some triggers, such as Local Proc Modules and Operations are containers for Proc modules, such as operations and entries, that must be explicitly called from other code. For more information, see [Proc Language](Proc.md "Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties.").  
![Callout number 4](../images/zzCallout4.png)|  The Triggers lists the triggers available for the object selected in the Structure. Icons indicate whether the there is code in the trigger and whether it is inherited from the application model. Select a trigger to open it in the Proc Editor.  
![Callout number 5](../images/zzCallout5.png)|  The Tags pane shows an alphabetical list of Proc operations and entries declared in the selected trigger. This is especially useful in Operations and Local Proc Modules triggers.  
![Callout number 6](../images/zzCallout6.png)|  The Server Page Layout Editor is  If you do not see the Layout Editor, choose View  ► Layout Editor, or click the icon  ![Layout icon](../images/layout_icon.png)in the Component Editor toolbar.   
![Callout number 7](../images/zzCallout7.png)|  Edit mode tabs enable you to switch views of the HTML code.  
![Callout number 8](../images/zzCallout8.png)|  The Selection Bar displays the current HTML element and enables you to navigate to parent elements up to <body>.  
  
  2. Define a component entity based on the ORDERS entity in the SALES application model.

     1. Click the entity icon in the Component Editor toolbar.  ![Insert Entity as Child icon](../images/icEntityAsChild.png).

Alternatively, right-click the root node in the Structure, and choose Insert Entity ► As Child from the context menu.

![Context menu for Insert Entity > As Child](../images/menuInsertEntity.png)

     2. Select the created entity node and, right-click, and choose Rename from the context menu.

     3. In the Rename Entity dialog, click the >> button next to Model Name and select the SALES model, then select the ORDERS entity, and click OK.

![Rename Entity to ORDERS.SALES](../images/renameEntityORDER.png)

The Structure tree now shows an entity node with name ORDER.SALES. 

![Component Data Structure with ORDERS entity as child of ORDER_DSP component](../images/structureOrders1.png)

  3. Load fields into the ORDERS component entity.

     1. Select ORDERS.SALES in the Structure.

     2. From the menu, choose Edit ► Load Fields.

     3. In the Load Fields dialog, click the X button to the left of Field Name to select all fields.

     4. Ensure that Include Labels is selected and click OK. 

![Load Fields for ORDERS entity](../images/loadFieldsORDERS.png)

The Structure pane now shows a set of labels and fields as child nodes of the entity node with name ORDERS.SALES. 

![Component Data Structure showing ORDERS entity, fields, and labels](../images/structureDspOrders.png)

This is the component structure that can be used for database I/O. You also use it to navigate to the objects in the structure so that you can edit their properties and Proc.

  4. Define the HTML layout of the DSP. Start by inserting the component fields into the layout.

     1. In the Component Editor, choose Edit ► Copy as HTML from the menu.

     2. Select the entity and all its labels and fields. Choose Vertical Table for the Layout Style, then click OK. 

![Tip icon](../images/tip_icon.jpg)Tip: You can use Ctrl+Click to select or de-select multiple items or Shift+Click to select a range of items.

![Copy Uniface objects as HTML dialog, with ORDER entity and fields selected](../images/copyHtmlDspORDERS1.png)

This generates an HTML layout based on the selected structure elements and puts that HTML on the clipboard.

     3. In the Layout Editor, select the text page content here and then paste the content of the clipboard into the layout. You can use `[Ctrl]`+`[V]`, or select Paste from the Edit menu or context menu. 

An HTML table is inserted according to the Entities Layout Style. 

![HTML layout of the SALESW_ORDER DSP, in Normal view](../images/layoutDspOrders1.png)

![Note icon](../images/note_icon.gif)Note: It is also possible to copy and paste the component structure, starting in the Layout Editor instead of the Component Editor. To do so, choose Insert ► Insert Uniface Object.

  5. Examine the layout and binding.

The table represents the entity. The labels are inside the first column and the fields in the second column. Each row represents one label/field combination. 

To find out which layout elements are bound to Uniface elements, you can position the cursor over an element to display a tooltip. 

     1. Move the mouse over the edit box in the upper right cell.

A tooltip shows the Uniface field represented by the element: **field** : ORDERNUM.ORDERS.SALES.

![Layout of SALESW_ORDER DSP, showing field binding in tooltip](../images/inputIdTooltip.png)

     2. Move the mouse over the label in the upper left cell. 

A tooltip shows the Uniface label represented by the element: **label** : ORDERNUM.ORDERS.SALES.

You can also select the element in the selection bar at the bottom of the editor window, and choose ID from the pop-up menu.

     1. Select the field in the lower right cell. Notice that the selection bar at the bottom of the Layout Editor shows the selected HTML branch: <body><table><tbody><tr><td><table><tbody><tr><td><span>

     2. On the selection bar, select the last HTML element <span>, right-click, and select ID from the menu. 

The submenu shows ufld:TOTAL.ORDERS.SALES.

![Layout of SALESW_ORDER DSP, showing field binding in context menu of Selection Bar](../images/spanIdTooltip.png)

     3. On the selection bar select the first HTML <tr> element, right-click, and select ID from the menu. 

The submenu shows: uocc:ORDERS.SALES, indicating that the <tr> element (table-row) is bound the Uniface occurrence ORDERS.SALES.

The ID attribute is used to bind HTML elements to component structure objects. The ID attribute specifies both the Uniface object type and the name.

Binding Element and Attribute |  Explanation  
---|---  
<label id="ulbl:ORDERNUM.ORDERS.SALES"> |  <label> element is bound to a Uniface label ORDERNUM.ORDERS.SALES  
<input id="ufld:ORDER_ID.ORDER.SALES"> |  <input> element is bound to a Uniface field ORDERNUM.ORDERS.SALES  
<tr id="uocc:ORDER.SALES"> |  <tr> element is bound to a Uniface occurrence ORDERS.SALES  
<table id="uent:ORDER.SALES"> |  <table> element is bound to a Uniface entity ORDERS.SALES  
  
  6. Compile the component and test it.

     1. From the menu of the Uniface Development Environment, choose File ► Test.

A dialog box appears with the message Component definition was modified since last compilation. Do you want to test or compile before testing?, click Compile.

     2. When the Test Server Page dialog is displayed, click OK.

![Test Server Page dialog](../images/testDspSALESW_ORDER.png)

![Note icon](../images/note_icon.gif)Note: The port number may be different in your environment. It is automatically assigned during installation, based on the available port numbers.

The specified server page is displayed in your default browser. Notice that actual field labels are now displayed.

![SALESW_ORDER running in browser](../images/chromeDspSALESW_ORDER1.png)

![Tip icon](../images/tip_icon.jpg)Tip: To define a different browser, choose Utilities ► Preferences ► Test Mode and set a different browser in the Test Browser preference.

     3. Enter a letter in the Order Number field, then move the cursor to another field.

Notice that a red border is displayed around the field. A syntax check performed in the browser has detected an error. 

![Order Number field, marked as In Error](../images/syntaxErrorInDsp.png)

     4. Replace the letter in the Order Number field with a number, then move the cursor to another field. 

Notice that the border returns to normal. The syntax error was a result of entering a character in a numeric field. 

Later in the tutorial, we will display the error message.

     5. Click on the Date field.

If your browser supports the HTML datepicker control, you can display a calendar widget to pick the date. 

![SALESW_ORDER showing date pciker calendar in Chrome browser](../images/chromeDspSALESW_ORDER2.png)

![Note icon](../images/note_icon.gif)Note: Some browsers, such as Firefox, do not support this HTML control, in which case the user needs to manually enter the date. 

**Next topic:** [Add Entity Control Buttons](tutorialWeb1_ControllingEntities.md "In this step, we add buttons to the dynamic server page so that we can create, save, and retrieve data.")