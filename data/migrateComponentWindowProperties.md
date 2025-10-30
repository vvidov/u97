[📋 Table of Contents](../toc.md)

---

# Migrate Component Window Properties

Migrate the HISTORY property to new properties that provide better control over how layout information is stored.

In Uniface 8, the HISTORY property determined whether the component layout was stored in the registry. In Uniface 9, this property is replaced by the Keep Layout State and Layout State Storage properties 

If the HISTORY property is found in a component, the Migration Utility does the following:

  * Sets Keep Layout State to true

  * Sets the Layout State Storage property as follows, depending on the value of HISTORY:

Value of HISTORY | Value of Layout State Storage  
---|---  
Instance | Instance  
Component | Component  
Default | Process  
  
  * If a component contains a Grid widget, the Grid widget property Layout State Storage is set to true.

**Related Information**  

[Keep Layout State](KeepLayout.md "Controls whether layout information is kept. Values are True \(default\) or False.")

[Layout State Storage](LayoutStorage.md "Determines how the layout state for forms and grid widgets is stored. Valid values are PROCESS, COMPONENT, or INSTANCE.")