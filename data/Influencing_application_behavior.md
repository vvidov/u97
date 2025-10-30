[📋 Table of Contents](../toc.md)

---

# Influencing Application Behavior

Once a function reaches the structure editor and is processed, the resulting behavior of your application depends on whether the behavior is defined by the developer, by the default trigger code, or by Uniface itself. 

Behavior that falls outside the scope of the structure editor, for example, where a form appears on your screen, is not covered by these categories. 

**Subtopics**

  * [Developer-Defined Behavior](DeveloperDefinedBehavior.md)  
Developer-defined behavior mainly equates to Proc code in triggers. Any Proc code that you place in a trigger, whether it is an adjustment of default Proc supplied by Uniface or entirely self-written, results in developer-defined behavior when that trigger is activated. 
  * Default Trigger Behavior  
All triggers have a default behavior, even if this is to do nothing. Entering your own Proc code in a trigger, or changing the default one, overrides this default behavior. The default behavior for most triggers is to do nothing because they contain no Proc code by default, and they do nothing when left empty. 
  * Uniface-Defined Behavior  
All structure editor functions have Uniface-defined behavior whether they activate triggers directly or not. You cannot define or redefine the behavior of structure editor functions, such as ^ZOOM and ^NEXT_OCC. Such functions do not directly activate triggers, but they do activate the structure editor.