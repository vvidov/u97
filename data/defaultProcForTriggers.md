[📋 Table of Contents](../toc.md)

---

# Default Proc for Triggers

Uniface default definitions are used when you create or generate a new startup shell, component, entity, or field. The defaults are stored in the Repository as regular definitions with reserved names.

In most cases, when you first create a trigger, Uniface initializes it with default Proc code. This occurs: 

  * For an application-level trigger, in the startup shell trigger definitions

  * For a component-level trigger, and for a header, trailer, and break frame-level trigger, in the component trigger definitions

  * For an entity-level or field-level trigger, in the application model definitions

![Note icon](../images/note_icon.gif)Note: Because the behavior for a menu item needs to be specified for each item, no default code is provided for menu-level triggers.

While Uniface provides default Proc code for each trigger, if this does not match your needs, you can define your own default Proc code. For example, you might decide that whenever the user performs ^ACCEPT, a store should take place. You could implement this by adding code that includes a store instruction in the default Proc for the Accept trigger.

![Caution icon](../images/caution_icon.jpg)Caution:

Changing the default Proc code affects all objects that you subsequently create.

**Subtopics**

  * [Customizing Default Proc Code for Triggers](customizing_Proc_code_for_triggers.md)  
By importing the udefault.xml file in your misc installation directory, you can access and modify the default Proc code that is supplied by Uniface.