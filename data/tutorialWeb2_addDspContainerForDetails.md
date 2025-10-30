[📋 Table of Contents](../toc.md)

---

# Add a DSP Container to Display the Details Part

In this step, we will add a DSPContainer field to serve as the detail in the master-detail construction. 

The value of this field is the name of a component instance of the SALESW_ORDER component. i

  1. Create a non-modeled component entity. 

     1. Select the ORDERS entity and click the icon to Insert Entity after the current object. 

     2. In response to the prompts, enter `SALES` as the application model name and `NonModel` (for "non-modeled entity") as the entity name.

Although this entity has SALES as it's model name, it exist only in the component.

  2. Create a field called ORDER_DETAIL in the NONMODEL entity. 

The value of this field is the name of a DSP component instance. In this case, it is the name of the SALESW_ORDER, component. At runtime, the component will be displayed in the location that this field is positioned in the layout. 

Property |  Value  
---|---  
Field Name |  ORDER_DETAIL  
Initial Value |  SALESW_ORDER  
Widget Type |  DspContainer  
Characteristics |  Non-Database  
Interface |  C40  
  
![nsert a field as a child of this entity and name it ORDER_DETAIL, and set the widget type of this field to Graphical content.DspContainer](../images/structureORDERLISTwithDspContainer.png)

  3. Copy the field to the layout, and paste it below the ORDERS table. 

We don't require any occurrence repetitions for this field (there is always only one), so there is no need to include the entity or the occurrence in the layout.

![Graphical content.](../images/layoutORDERLIST2.png)

  4. Compile and test the DSP.

The web page shows both the SALESW_ORDERLIST and the SALESW_ORDER, but the SALESW_ORDER, is empty because this DSP contains no Proc code to automatically retrieve data. 

![SALESW_ORDERLIST running in browser, showing SALESW_ORDER as embedded DSP](../images/chromeORDERLIST2.png)

At this stage, there is no way to display the details of an order selected in the order list. 

  5. Remove SALESW_ORDER as the Initial Value of the ORDER_DETAIL field, then compile and test again

The SALESW_ORDER is no longer displayed. 

Although the initial value was useful in demonstrating that the DspContainer can be used to embed another DSP in a web page, in a master-detail construction, it should only be visible if it displays the data for a specific order. 

![Tip icon](../images/tip_icon.jpg)Tip: By assigning an empty value or a DSP instance name to the DspContainer field, you can hide or display DSPs as required.

## What to Do Next

In the subsequent steps, we will add a Details button to the SALESW_ORDERLIST, and modify SALESW_ORDER to make it work better as an embedded DSP.

**Previous topic:** Create a DSP to Display a List of Orders

**Next topic:** Edit DSPs to Display Details

**Related Information**  

[DspContainer](dsp_dspContainer.md "The DspContainer DSP widget provides a mechanism for embedding multiple DSPs in a Web page.")