[📋 Table of Contents](../toc.md)

---

# Testing Windows CE Applications in the Development Environment

You can test application functionality in the Development Environment, but the look and feel is very different so user interface testing must occur on the mobile device itself.

  * In the Development Environment, test components and menus individually, and use the Debugger to identify problems. 

  * Test application functionality, not the look and feel of the application on a mobile platform. The user interface of a mobile application is very different from what you see in the Development Environment and there are restrictions on the type of widgets that you can use.

For example, if you have used a widget that is not supported on Windows CE, problems will only become apparent when you test it on the device itself.

  * If you are using the classic mixed storage for compiled objects, ensure that the assignment file you are using contains the following settings:
        
        [SETTINGS]
        $SEARCH_OBJECT = FILE_ONLY ; forces use of the DOL file, which reflects the deployment assignment 
        $VARIATION = LibraryName ; needed for menus, panels and other global objects

With [$SEARCH_OBJECT](SEARCH_OBJECT.md "Specify the order of searching for compiled objects in classic deployment.") = FILE_ONLY, you will need to update the DOL file after every change to a menu, panel, or other global object.

**Related Information**  

[Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.")

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")