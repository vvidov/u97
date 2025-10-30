[📋 Table of Contents](../toc.md)

---

# Create a Form to Show a Calendar 

In this step, we create a popup form that displays a calendar widget so that the user can select a date instead of typing one in. 

  1. Create a popup form called SALES_CALENDAR.

     1. In the Component Editor, choose File New, and enter the name `SALES_CALENDAR`.

     2. Go to the Form Properties and set the following Geometry properties: 

        * Width: 32
        * Depth: 16
     3. Go to Window Properties and change the Window Type to Popup. 

A popup window is a secondary window, so properties affecting the title bar are automatically switched off. 

![Window Properties for SALES_CALENDAR form](../images/windowPropsCalendar.png)

  2. Draw a non-modeled entity called CALENDAR, with dimensions 32x16 characters (the same as that of the form).

  3. Create a field with a MonthCalendar widget and draw it with the dimensions 30x12 characters. Rename it to CALENDAR_FLD.

  4. Define a Command Button under CALENDAR_FLD and name it OK_BTN and set its Initial Value to OK. 

  5. Enter Proc code in the following triggers:

Object Name |  Trigger |  Proc code  
---|---|---  
SALES_CALENDAR |  Execute | 

         params
          date pDate : IN
         endparams
         
         ; initialize the date field
         if pDate != ""       ; assign the provided date
           CALENDAR_FLD=pDate   
         else
           CALENDAR_FLD=$date ; assign today's date
         endif
         
         edit

![Note icon](../images/note_icon.gif)Note: When the Execute trigger of a form contains code, it must include an edit or display Proc statement to display the form.  
OK_BTN |  <Detail> | 
         
         activate $instanceparent.setDate(CALENDAR_FLD)
         exit  
  
  6. Compile the SALES_CALENDAR form.

The Execute trigger specifies that an IN parameter is expected, so it is only possible to test the component by activating it from another SALE_ORDER

  7. Open the SALES_ORDER form.

  8. Create a CommandButton beside the DATE field with the following properties:

Name |  SHOW_CALENDAR_BTN  
---|---  
Initial Value |  >>  
Characteristics |  Control  
Interface |  C2  
<Detail> | 

         variables
           string vList
         endvariables
         
         ; create list of instance properties
         putitem/id vList,"windowstype", "popup"
         putitem/id vList, "fieldname", "DATE"
         
         ; create a new instance of SALES_CALENDAR and activate it
         newinstance "SALES_CALENDAR", "Calendar", vList
         activate "Calendar".exec(DATE.ORDERS)  
  
  9. Create an operation to set the date using the value from the SALES_CALENDAR form.

In the Operations trigger of the component, add the following code:
         
         public operation setDate
         params
           date pDate : IN 
         endparams
         
         DATE.ORDERS = pDate
         
         end; setDate

This operation is activated from the SALES_CALENDAR to set the date.

  10. Compile and test the SALES_ORDER form.

     1. Choose File ► Test to test SALES_ORDER. 

     2. From the menu of SALES_ORDER, choose Edit ► Retrieve.

     3. Select an order and click the >> button.

CALENDAR appears for you to choose a date.

![SALES_ORDER has called the SALES_CALENDAR form](../images/testCalendarWidget.png)

     4. Select a date, for example, 22/8/2015 and click OK.

The new date is set in the Date field, and will be stored when you click Save.

**Previous topic:** [Add the Menu Bar to the Form and Application](tutorialDesktop2_Add_MenuBar.md "In this step, we will edit the form and application definitions to use the menus we have previously defined.")

**Next topic:** Deploy the Updated Application

**Related Information**  

[Month Calendar](monthCalendar.md "The calendar widget displays a month calendar to enable the user to select a date.")

[Popup Forms](PopupForms.md "Popup forms are displayed as secondary windows that are anchored to a field, although their position is completely configurable. They can be used in situations where you want to display or gather a limited amount of data, for example, in a ribbon bar or super tooltip.")