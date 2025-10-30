[📋 Table of Contents](../toc.md)

---

# Add a User-Defined JavaScript Function

In this step, we add a JavaScript function to correct rounding errors that can occur in computer calculations.

  1. Open the SALESW_ORDERLIST component.

  2. In the Layout Editor, click the Source tab and position the cursor before the </head> tag.

User-defined JavaScript functions are often declared in the HTML header of a web page. Although the calculation is performed in SALESW_ORDER, it is an embedded DSP, so it's header is not used. The function therefore needs to be added to the HTML header of SALESW_ORDERLIST.

![Graphical content.](../images/sourceLayoutEditor.png)

  3. Add the following code: 

         <script type="text/javascript">  
          //Define the function interface
          function Round(Number, DecimalPlaces) {
          //Use the Math object functions to create a rounding calculation
           return Math.round(parseFloat(Number) * Math.pow(10, DecimalPlaces)) / Math.pow(10, DecimalPlaces);
          }
         </script>

The <script> tag defines a processing instruction, in this case, JavaScript. The function makes use of the JavaScript Math object, which is always available, to round a number to a given number of decimal places.

  4. Compile the DSP. 

  5. Open the SALESW_ORDER component.

  6. Edit the OnChange triggers of UNIT_PRICE and QUANTITY, adding the following code after total = Number(fld1) * Number(fld2); :
         
         total = Round(total,2);

  7. Compile the component, then test SALESW_ORDERLIST.

Edit the UNIT_PRICE and quantity fields. You should no longer get rounding errors.

## What to Do Next

![Tip icon](../images/tip_icon.jpg)Tip: Instead of defining JavaScript functions in the header itself, you can define them in a separate file and include the file in the DSP header. This is especially useful if you have functions that need to be available to many DSPs in your application.

For example, if you create a file myFunctions.js containing your code, you can reference it in the HTML header as follows:

     <script type="text/javascript" language="javascript" src="../common/myFunctions.js"></script>

In the default installation, the JavaScript file should located in /uniface/webapps/uniface/common directory.

Now that the line total calculation is working correctly, we can turn to updating the order total by defining a web operation.

**Previous topic:** Define OnChange Triggers for UNIT_PRICE and QUANTITY

**Next topic:** Define and Activate a Web Operation