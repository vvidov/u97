[📋 Table of Contents](../toc.md)

---

# Compiling Components in a Subsystem

In the Component Integration Editor you can compile several components in one subsystem, or components from several subsystems. This allows you to edit components at different stages and compile them in one step. 

Only components that have been modified since the last compilation are compiled. When you compile a non-Uniface component, the signature of this component is compiled.

  1. To determine when a component is compiled, choose View ► Compile after Edit and select an option.

Table 1. Compile After Edit Options Option  |  Meaning   
---|---  
always  |  The component is compiled when you leave the component. However, the compiler cannot compile include Proc code at this stage.  If you select this option and then edit a component in the component editor, your updates might not appear in the Component Integration Editor. This problem occurs when you start another component in the Component Editor.  To see your changes in the Component Integration Editor, choose  Component  ► Compile .   
ask me  |  Uniface prompts you to compile the component when you leave it.   
never (on refresh)  |  Compile the component by choosing  View  ► Compile & Refresh . This also rebuilds the component interaction diagram for the components that have been compiled.  
  
  2. To compile a single component, select the component and choose Component ► Compile.

  3. To compile several components:

     1. Choose View ► Compile after Edit ► never (on refresh).

     2. Open and edit the components you want to modify.

     3. If the components are in one subsystem, select the subsystem. If the components are in several subsystems, or not in a subsystem select the Repository.  ![Repository icon](../images/u7_mscaex.gif)

     4. Choose View ► Compile & Refresh or click  ![Synchronize icon](../images/u7_expsyn.png).

![Note icon](../images/note_icon.gif)Note: Each time the Component Integration Editor is started, all global objects and components compiled since the last session are incorporated into the component interaction diagram. If there are many compiled objects, for example, after migrating an application, there could be a considerable delay.

If you compile using the Generate Info Messages compile preference, the compiler writes information messages to the message frame. To see the message frame, choose View ► Message Frame.

**Related Information**  

[Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")