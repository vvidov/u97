[📋 Table of Contents](../toc.md)

---

# Proc for Generic Objects in Component Templates

To create references to generic objects in the Proc modules of your component templates, enclose the names of the generic objects in angled brackets (< >).

Table 1. Meta Proc references Object  |  Meta Proc reference  |  Example   
---|---|---  
Generic entity  | <EntityName> | <E_LIST>  
Generic field in component entity  | <FieldName.EntityName.ModelName> | <F_NAME.COMPY.MODEL1>  
Generic field in generic entity  | <FieldName.<EntityName>> | <F_NAME.<E_LIST>>  
Global constant  | <GlobalConstantName> | <OK>  
Component constant  | <ComponentConstantName> | <ERROR>  
  
When you define a Proc module in any trigger of a component template, it is inherited when you create an attached component based on the template.

References to generic entities and fields are resolved to the bound entity or field when you compile the component template instance.

If you update the Proc code in the attached component, the inheritance from the template is temporarily broken. To restore the template default, double-click the appropriate trigger.