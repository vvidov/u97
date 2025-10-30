[📋 Table of Contents](../toc.md)

---

# Using Component Templates

When you use a template to build a component, all generic objects must be bound to a model or dummy object. Model entities and fields in a component template do not need to be bound .

  1. When creating a new component, choose Use component template and select a component template from the list.

This displays the Bind Entities and Fields dialog box. The Source Entity section displays the entity or entities defined in the component template. The Source Field section displays the fields defined in the component template. 

  2. Specify the target entities and models to which you want to bind the source entities in the target fields or enter a non-modeled entity or field. 

  3. Specify the target fields to which you want to bind the source fields in the Target Field.

An attached component (instance of the component template) is now created. The source entities and fields in the template are bound to the model entities and fields you have specified.

## What to Do Next

If you need to detach a component from its template, right-click the attached component and choose File ► Detach Template.. All links to previously inherited properties are broken and cannot be reestablished. Proc modules using generic references are resolved.

**Related Information**  

Component Templates