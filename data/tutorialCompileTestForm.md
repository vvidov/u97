[📋 Table of Contents](../toc.md)

---

# Compile and Test the Component

In this step, we compile and test the form, creating some orders and their order lines, storing and retrieving the data.

  1. From the menu, choose File ► Compile, or click the Compile icon in the tool bar.  ![Graphical content.](../images/compileIcon.png)

You can view the compile results in the message line at the bottom of the screen. You can view the entire results in the message frame by selecting View ► Message Frame.

  2. From the menu, select File ► Test, or click the Test Component icon  ![Test Component icon](../images/testComponentIcon.png). 

  3. Enter a letter in the Order Number field.

Notice that it is not possible to move the cursor to another field, and that the message line at the bottom of the Uniface window reports an error message.

![Message line showsing error 0123.](../images/messageLineWithError.png)

  4. Correct the value in the Order Number field and enter data in the other fields for the ORDERS and ORDERLINE.

![Runtime SALES_ORDER form with data](../images/testForm1.png)

  5. Press Ctrl+s to store the entered data. 

A message 1805 Store successful appears in the message line.

You can use the following keys to manipulate the data and exit from the execution of the form. 

Key combination |  Function  
---|---  
Ctrl+g |  Clear data  
Ctrl+r |  Retrieve data  
Ctrl+a |  Exit with validation  
Ctrl+q |  Exit without condition  
Ctrl+k |  Display the function key help message  
  
![Note icon](../images/note_icon.gif)Note: These key combinations activate runtime structure editor functions that cause the associated triggers to be fired. The triggers activated by these functions contain default Proc code, ensuring that you can read and write data to a database without doing any coding yourself. 

  6. Press Ctrl+q to quit the running form.

**Further Reading**  

[Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")

[Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.")

[Gold and Super Key Combinations](GOLD_and_SUPER_key_combinations_IS.md "Gold and Super key combinations are defined with ^GOLD_BASE_SET. By default, these key combinations are available in all keyboard translation tables in the USYS library that support a Gold key.")

[Structure Editor Functions](structureEditorFunctions.md "A structure editor function is a request for the structure editor to perform the indicated action. It is processed by the structure editor when its associated event reaches the front of the event input queue.")

**Previous topic:** Create a Form for the User Interface

**Next topic:** Refine the User Interface