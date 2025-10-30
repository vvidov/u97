[📋 Table of Contents](../toc.md)

---

# Developing Applications for Windows CE

Microsoft Windows CE is a deployment platform only, so developing a Uniface application is the same as developing a client/server application. The restrictions imposed by mobile devices add constraints that you need to work within, and require additional testing to ensure that the user interface works properly.

  * Define form components with the correct size and orientation for your targeted device. For more information, see [Defining Forms for Windows CE Applications](definingFormsforMobile.md "When creating forms for mobile applications, it is recommended that you define templates that set the dimensions and properties as recommended in the these guidelines.").

  * Define the menus and panels that are appropriate to the device. For more information, see [Defining Menus for Windows CE Applications](definingMenusForMobile.md "You can implement menus for mobile application just as you do for normal client/server applications.").

  * If you want to assign hot keys to application actions, program the Asynchronous Interupt trigger to recognize the button inputs and add button mappings to the registry. For more information, see Programming Hot Keys for Windows CE and [[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key."). 

  * Test the application on a device emulator and/or the target device. For more information, see Testing and Debugging Applications on Windows CE.

**Subtopics**

  * [Defining Forms for Windows CE Applications](definingFormsforMobile.md)  
When creating forms for mobile applications, it is recommended that you define templates that set the dimensions and properties as recommended in the these guidelines.
  * [Defining Menus for Windows CE Applications](definingMenusForMobile.md)  
You can implement menus for mobile application just as you do for normal client/server applications. 
  * Programming Hot Keys for Windows CE  
To assign application actions to hot keys, you need to register the key to Uniface, and define an action for it to perform. 

**Related Information**  

Developing a Uniface Application

Developing for Windows CE