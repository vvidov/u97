[📋 Table of Contents](../toc.md)

---

# Create a DSP to Display a List of Orders

In this step, we create a dynamic server page to act as the master in the master-detail construction, which will display a non-editable list of orders. 

Create a DSP called SALESW_ORDERLIST, containing selected fields of the ORDERS entity. It will serve as the master in the master-detail construction, so the fields do not need to be editable. Instead of the default Widget Type, they use the StaticText widget. The Status field needs to be formatted to use the representation rather than the value of the field.

  1. Create a new DSP with the name SALESW_ORDERLIST.

Start the DSP Editor and choose File ► New and enter `SALESW_ORDERLIST` as the Name. 

  2. Add the ORDERS entity and selected fields to the component structure and layout.

     1. In the component editor, add the ORDERS entity, and its ORDERNUM, DATE, CUSTOMER, and STATUS fields.

Because SALESW_ORDERLIST is intended only to provide a data overview, it is not necessary to include all ORDERS fields.

![Structure of SALESW_ORDERLIST](../images/structureSALESW_ORDERLIST.png)

  3. Prevent users from editing ORDERS occurrences in the list.

Editing ORDERS will only be possible in the detail part of the page, so providing interactive widgets in the list is undesirable. 

![Note icon](../images/note_icon.gif)Note: By default (as defined in usys.ini), non-interactive widgets, such as StaticText, are configured as NED (non-editable), causing Uniface to protect the field data from unauthorized modifications. If the data is altered or tampered with using JavaScript or DOM debugger tools, Uniface will generate a security error when the data is submitted to the server. 

     1. Change the Widget Type of all the fields to StaticText.

![Properties of Status field with Widget Type changed to StaticText](../images/statusWidgetProps.png)

     2. Edit the Format trigger of the STATUS field so that it displays the representation and not the actual value of the field.
            
            ;Format trigger of STATUS.ORDERS.SALES
            $format = $item($format, $valrep(STATUS)) ;Format the value as representation

  4. Copy the component structure to the layout.

     1. Choose Copy as HTML from the context menu. Select the entity, fields and labels, and choose Horizontal Table as the layout style.

![Copy the ORDERS entity and fields as HTML](../images/copyHtmlORDERLIST.png)

     2. In the Layout Editor, paste the copied layout.

![Layout of ORDERS entity with fields as StaticText widgets](../images/layoutORDERLIST.png)

  5. While in the layout, add a title to the web page. 

     1. Switch to the Source view and edit the title fo the component to `Maintain Orders`.

     2. Add an HTML heading, for example: 
            
            <h1>Maintain Sales Orders</h1>

![Change the Title of the DSP displayed in the borwser tab](../images/layoutTitleORDERLIST.png)

  6. Add the following code to the Execute trigger of the component:
         
         ;Execute trigger of SALESW_ORDERLIST
         public web
         retrieve/e "ORDERS.SALES"
         return 0

  7. Compile and test the DSP.

A title is displayed on the tab and the web page. Try editing the fields. This should not be possible because the StaticText widget does not allow it.

![SALESW_ORDERLIST running in browser, with data](../images/chromeORDERLIST1.png)

**Next topic:** [Add a DSP Container to Display the Details Part](tutorialWeb2_addDspContainerForDetails.md "In this step, we will add a DSPContainer field to serve as the detail in the master-detail construction.")