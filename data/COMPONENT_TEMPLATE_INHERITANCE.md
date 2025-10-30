[📋 Table of Contents](../toc.md)

---

# Component Template Inheritance

When you create an attached component using a component template, all properties and Proc code defined at component-level in the template are used in the attached component. Properties are inherited or copied. Inherited properties are linked to the attached component. When inherited properties are changed in the template, they are reflected in the template instance. Copied properties are not.

Proc code in triggers is always inherited. Component variations of entity and field properties defined in the template are copied to an attached component, but are not inherited.

In the attached component, if you change properties or Proc code that are inherited, the template inheritance is temporarily broken and a component variation of the property or Proc code is created. To restore template values: 

  * For component and window properties, double-click the property.

  * For Proc code, double-click the relevant trigger name.

Properties are restored from where they are inherited.

The following table shows how properties and Proc code are inherited from a template to its instances:

Table 1. Component template inheritance Properties and Proc code  |  Inherited from  |  Comments   
---|---|---  
Application model  |  Application model  |  All model properties are inherited form the application model, not the template.   
Component-level:  Component properties  Window properties  HTML properties  |  Template  |  All component, window and HTML properties are inherited. You do not need to recompile the template instance to inherit updates made in the template.   
Proc code in any in-database trigger at model or component level  |  Template  |  Always compile instances after changing code.   
Proc code in non-database entities or fields  |  Not inherited  |  Proc code defined in non-database triggers is not inherited.   
Operations  |  Template  |  All operations in the Operations trigger are inherited.   
Locking properties  |  Application model  |  Locking properties are inherited from the model and cannot overridden by the component template.   
  
![Note icon](../images/note_icon.gif)Note: Proc code that is updated in a template must be recompiled in all components attached to that template.